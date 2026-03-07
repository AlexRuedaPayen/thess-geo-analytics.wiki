<hr>

<h3>Parameters</h3>

<ul>

<li>
<code>aoi_id</code>  
→ identifier of the AOI currently processed
</li>

<li>
<code>cogs_dir</code>  
→ directory containing NDVI composite rasters  
(personal note: careful with this one, the recent version changed a bit to accommodate pipeline tests)
</li>

<li>
<code>year_start</code>  
→ lower year bound (legacy parameter, optional)
</li>

<li>
<code>year_end</code>  
→ upper year bound (legacy parameter, optional)
</li>

<li>
<code>recompute_climatology</code>  
→ if <code>False</code>, reuse already existing climatology rasters if they are found
</li>

<li>
<code>verbose</code>  
→ print additional information and warnings during execution
</li>

<li>
<code>nodata</code>  
→ fallback NoData value for NDVI rasters  
(default here is <code>-9999.0</code>)
</li>

<li>
<code>min_years_for_climatology</code>  
→ minimum number of distinct years before we start trusting the climatology a bit more  
(personal note: below that it still works, but it can get noisy)
</li>

</ul>

<hr>

<h3>Inputs</h3>

<p>
Expected inputs in <code>outputs/cogs/</code>:
</p>

<ul>

<li><code>ndvi_YYYY-MM_&lt;aoi_id&gt;.tif</code>  
→ monthly composites</li>

<li><code>ndvi_YYYY-Qn_&lt;aoi_id&gt;.tif</code>  
→ quarterly composites</li>

</ul>

<p>
Outputs are also written in <code>outputs/cogs/</code>:
</p>

<ul>

<li><code>ndvi_climatology_median_MM_&lt;aoi_id&gt;.tif</code>  
→ monthly climatology rasters</li>

<li><code>ndvi_climatology_median_Qn_&lt;aoi_id&gt;.tif</code>  
→ quarterly climatology rasters</li>

<li><code>ndvi_anomaly_YYYY-MM_&lt;aoi_id&gt;.tif</code>  
→ monthly anomaly rasters</li>

<li><code>ndvi_anomaly_YYYY-Qn_&lt;aoi_id&gt;.tif</code>  
→ quarterly anomaly rasters</li>

</ul>

<p>
Additional preview outputs in <code>outputs/figures/</code>:
</p>

<ul>
<li><code>ndvi_anomaly_&lt;period&gt;_&lt;aoi_id&gt;_preview.png</code></li>
</ul>

<p>
Assumption:
</p>

<ul>
<li>rasters are assumed to cover at least ~95% of the AOI</li>
</ul>

<hr>

<h3>Goal</h3>

<p>
Build pixel-wise NDVI climatology rasters and then NDVI anomaly rasters from already existing monthly or quarterly NDVI composites.
</p>

<p>
The idea is:
</p>

<ul>
<li>group rasters by month of year or quarter of year</li>
<li>compute a pixel-wise median climatology for each month / quarter</li>
<li>subtract this climatology from each observed period raster to build the anomaly map</li>
</ul>

<p>
So roughly:
</p>

<pre>
NDVI composites
    → climatology rasters
    → anomaly rasters
</pre>

<hr>

<h3>Run</h3>

<ul>

<li>resolve <code>cogs_dir</code>  
(personal note: this one changed recently for pipeline tests, so worth being careful)</li>

<li>discover and classify TIFFs into:
<ul>
<li>monthly composites</li>
<li>quarterly composites</li>
</ul>
</li>

<li>check that at least one NDVI composite exists  
(otherwise the pipeline is probably not consistent upstream)</li>

<li>build or load monthly climatologies</li>

<li>build or load quarterly climatologies</li>

<li>for each existing composite, build its anomaly raster using the corresponding climatology raster</li>

</ul>

<hr>

<h3>Discovery</h3>

<p>
<code>_discover_composites(params, cogs_dir)</code>
</p>

<p><b>Goal</b></p>

<ul>

<li>scan the COG directory for files named like:
<ul>
<li><code>ndvi_YYYY-MM_&lt;aoi&gt;.tif</code></li>
<li><code>ndvi_YYYY-Qn_&lt;aoi&gt;.tif</code></li>
</ul>
</li>

<li>separate them into:
<ul>
<li>a monthly dictionary</li>
<li>a quarterly dictionary</li>
</ul>
</li>

<li>store for each entry:
<ul>
<li>year</li>
<li>month or quarter</li>
<li>path to the raster</li>
</ul>
</li>

<li>optionally filter by <code>year_start</code> / <code>year_end</code></li>

</ul>

<p>
Returned dictionaries:
</p>

<ul>
<li><code>monthly: { "YYYY-MM": (year, month, path) }</code></li>
<li><code>quarterly: { "YYYY-Qn": (year, quarter, path) }</code></li>
</ul>

<hr>

<h3>Climatology helpers</h3>

<p>
Two helper functions define output climatology filenames:
</p>

<ul>
<li><code>_climatology_tif_for_month(...)</code></li>
<li><code>_climatology_tif_for_quarter(...)</code></li>
</ul>

<p>
They simply build paths like:
</p>

<ul>
<li><code>ndvi_climatology_median_05_el522.tif</code></li>
<li><code>ndvi_climatology_median_Q2_el522.tif</code></li>
</ul>

<hr>

<h3><code>_build_or_load_quarterly_climatology(quarterly, params)</code></h3>

<p><b>Goal</b></p>

<p>
Build a dictionary where:
</p>

<ul>
<li>key = quarter of the year</li>
<li>value = path to the climatology TIFF</li>
</ul>

<p>
Personal note: this is the more used version for now.  
The monthly one works almost the same way, but monthly extraction is currently more computationally expensive.
</p>

<hr>

<h4>Simplified workflow</h4>

<ul>

<li>create an empty output dictionary for climatology rasters</li>

<li>if <code>recompute_climatology = False</code>, check whether climatology TIFFs already exist</li>

<li>if they exist, store them directly in the output dictionary and reuse them</li>

<li>build two dictionaries:
<ul>
<li><code>quarter_paths</code>  
→ list of TIFF paths for each quarter</li>
<li><code>quarter_years</code>  
→ list of corresponding years for each quarter</li>
</ul>
</li>

<li>for each quarter:
<ul>
<li>if climatology already exists and recomputation is disabled, skip</li>
<li>count the number of distinct years</li>
<li>emit a warning if the number of years is too small</li>
<li>choose the first raster as template for the output profile</li>
<li>create the output climatology TIFF path</li>
<li>open all rasters for that quarter</li>
<li>compute a pixel-wise median climatology block by block</li>
<li>write the result into a new climatology TIFF</li>
<li>build overviews for GIS visualization</li>
<li>store the result path in the output dictionary</li>
</ul>
</li>

</ul>

<hr>

<h3>Important part — where the TIFF is actually transformed</h3>

<p>
This is the central transformation of the class.
</p>

<p>
Here we are not just reading a TIFF for stats.  
We actually create a <b>new raster TIFF</b> representing the climatology of a period-of-year.
</p>

<p>
So the transformation is:
</p>

<pre>
multiple NDVI period rasters
    → one climatology raster
</pre>

<p>
Example:
</p>

<pre>
ndvi_2021-Q2_el522.tif
ndvi_2022-Q2_el522.tif
ndvi_2023-Q2_el522.tif
    → ndvi_climatology_median_Q2_el522.tif
</pre>

<p>
This new TIFF stores, pixel by pixel, the median NDVI of that quarter across years.
</p>

<hr>

<h4>How the new climatology TIFF is created</h4>

<ul>

<li>take the first raster of the group as template  
(personal note: need to be careful here — if one period has no valid representative value, it would be better to catch exceptions more explicitly)</li>

<li>copy its raster profile</li>

<li>update the profile to ensure:
<ul>
<li><code>dtype = float32</code></li>
<li><code>count = 1</code>  
→ one NDVI band only, which is in the spirit of the code</li>
<li><code>nodata = params.nodata</code></li>
<li><code>tiled = True</code></li>
<li><code>compress = "deflate"</code>  
→ file compression, I did not investigate it very seriously yet, might be worth looking at later</li>
</ul>
</li>

<li>open the output TIFF in write mode with Rasterio</li>

<li>loop over all windows / blocks of the raster</li>

<li>for each block:
<ul>
<li>read the corresponding window in every input dataset</li>
<li>cast it to <code>np.float32</code>  
(personal note: standard here, but maybe should become a soft parameter instead of hardcoded)</li>
<li>replace NoData with <code>np.nan</code> so NumPy statistics behave correctly</li>
<li>ignore noisy warnings when all values are NaN</li>
<li>stack all arrays</li>
<li>compute the pixel-wise median with NumPy</li>
<li>convert NaN back to nodata</li>
<li>write the resulting block to the output raster</li>
</ul>
</li>

<li>once all windows are written:
<ul>
<li>build raster overviews for GIS zooming</li>
<li>store the output TIFF path in the climatology dictionary</li>
</ul>
</li>

</ul>

<hr>

<h3><code>_build_or_load_monthly_climatology(monthly, params)</code></h3>

<p><b>Goal</b></p>

<p>
Same general logic as the quarterly climatology, but grouped by month of year instead of quarter.
</p>

<p>
So:
</p>

<pre>
all January rasters across years
    → January climatology raster

all February rasters across years
    → February climatology raster
...
</pre>

<p>
Personal note: this part is used less at the moment because monthly extraction is more computationally expensive.
</p>

<hr>

<h3>How anomalies are built</h3>

<p>
Once climatology rasters exist, the pipeline builds anomalies for every available period raster.
</p>

<p>
The formula is:
</p>

<pre>
anomaly(period) = ndvi(period) - climatology(period_of_year)
</pre>

<p>
So for example:
</p>

<ul>
<li><code>ndvi_2022-05_el522.tif</code> is compared to the monthly climatology for May</li>
<li><code>ndvi_2021-Q3_el522.tif</code> is compared to the quarterly climatology for Q3</li>
</ul>

<p>
The output is a new anomaly TIFF plus a preview PNG.
</p>

<hr>

<h3><code>_read_ndvi_with_profile(comp_path, params)</code></h3>

<p><b>Goal</b></p>

<p>
Read an NDVI raster as <code>float32</code>, convert NoData to <code>NaN</code>, and also return the full raster profile.
</p>

<p>
Returned values:
</p>

<ul>
<li>the raster as a NumPy array</li>
<li>the updated profile</li>
</ul>

<p>
This is useful later because anomaly writing needs both:
</p>

<ul>
<li>the pixel values</li>
<li>the raster metadata / profile to write the new GeoTIFF correctly</li>
</ul>

<hr>

<h3><code>_read_ndvi_as_float(clim_path, params)</code></h3>

<p><b>Goal</b></p>

<p>
Extract a TIFF into a NumPy array and return it with its NoData value.
</p>

<p>
So this is the lighter version:
</p>

<ul>
<li>read raster</li>
<li>cast to <code>float32</code></li>
<li>turn NoData into <code>NaN</code></li>
<li>return array + nodata</li>
</ul>

<p>
Personal note: this function looks reusable and should probably be generalized in a future version of the project.
</p>

<hr>

<h3><code>_write_climatology_geotiff(...)</code> and <code>_write_anomaly_geotiff(...)</code></h3>

<p><b>Goal</b></p>

<p>
Write a NumPy array back to a proper GeoTIFF using a valid raster profile.
</p>

<ul>

<li>replace <code>NaN</code> with the configured NoData value</li>

<li>use the profile to preserve:
<ul>
<li>CRS</li>
<li>transform</li>
<li>band count</li>
<li>compression</li>
<li>tiling</li>
</ul>
</li>

<li>write the raster to disk</li>

<li>build overviews for GIS visualization</li>

</ul>

<p>
Same logic applies to both climatology and anomaly writing.
</p>

<hr>

<h3><code>_build_anomaly_for_period(label, comp_path, clim_path, cogs_dir)</code></h3>

<p><b>Goal</b></p>

<p>
For each period composite (which is already a median of observations over that period),
subtract each pixel NDVI value from its climatological value for the same month or quarter.
</p>

<p>
As a result, we obtain an anomaly time series in raster form.
</p>

<p>
Simplified workflow:
</p>

<ul>

<li>read the climatology raster into an array</li>

<li>read the aggregated NDVI composite into an array + profile</li>

<li>check that both shapes match  
(this is important — otherwise subtraction would be meaningless)</li>

<li>subtract the two arrays:
<pre>anomaly = ndvi_composite - climatology</pre>
</li>

<li>write the resulting anomaly array to a new GeoTIFF using the output profile</li>

<li>also write a preview PNG for quick inspection</li>

</ul>

<hr>

<h3>Warnings / trust level</h3>

<ul>

<li>if the number of distinct years used for a climatology is below <code>min_years_for_climatology</code>, a warning is emitted</li>

<li>the code still computes the climatology, but it may be noisy</li>

<li>this is especially important for sparse time series</li>

</ul>

<hr>

<h3>Overviews</h3>

<p>
After writing each climatology raster, the code builds overviews:
</p>

<ul>
<li><code>2</code></li>
<li><code>4</code></li>
<li><code>8</code></li>
<li><code>16</code></li>
</ul>

<p>
using nearest-neighbour resampling.
</p>

<p>
This is mainly for QGIS or other GIS software zooming convenience.
</p>

<hr>

<h3>Personal notes / criticism</h3>

<ul>

<li>there is currently no real exception-handling strategy inside the climatology building loops</li>

<li>that is poor coding and should be improved</li>

<li>the code assumes that all input TIFFs in a given month or quarter share a compatible raster profile</li>

<li>this is expected, but it would still be better to prove / validate it explicitly</li>

<li>the NoData convention is hardcoded here through <code>params.nodata</code>  
(personal note: might be worth merging that with the configuration used in the NDVI processor to avoid subtle bugs)</li>

<li>the first raster is used as the output template, which is practical but slightly fragile</li>

<li>the monthly version is heavier computationally, so right now the quarterly version is more central in practice</li>

</ul>

<hr>

<h3>Summary</h3>

<p>
This class takes already existing NDVI composite rasters and turns them into:
</p>

<ul>
<li>pixel-wise climatology TIFFs</li>
<li>pixel-wise anomaly TIFFs</li>
<li>preview PNGs</li>
</ul>

<p>
The key transformation is real geospatial raster processing:
</p>

<pre>
multiple NDVI rasters from the same month / quarter across years
    → one new climatology GeoTIFF
    → then anomaly GeoTIFFs derived from it
</pre>

<hr>