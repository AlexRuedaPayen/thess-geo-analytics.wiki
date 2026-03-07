<hr>

<h3>Regex helpers</h3>

<p>
Used to detect whether a period is:
</p>

<ul>
<li>a <b>month</b> (<code>YYYY-MM</code>)</li>
<li>a <b>quarter</b> (<code>YYYY-Q1</code> to <code>YYYY-Q4</code>)</li>
<li>or more generally any valid <b>period</b></li>
</ul>

<p>
Helpers:
</p>

<ul>
<li><code>_MONTH_RE</code> → monthly periods only</li>
<li><code>_QUARTER_RE</code> → quarterly periods only</li>
<li><code>_PERIOD_RE</code> → either month or quarter</li>
</ul>

<hr>

<h3>Parameters</h3>

<ul>

<li>
<code>aoi_id</code>  
→ identifier of the AOI currently processed
</li>

<li>
<code>in_stats_csv</code>  
→ optional input stats table to reuse instead of recomputing NDVI period statistics
</li>

<li>
<code>allow_fallback_from_cogs</code>  
→ if the stats table is missing, allow recomputing statistics directly from NDVI COG rasters
</li>

<li>
<code>out_csv</code>  
→ output climatology table (legacy naming)
</li>

<li>
<code>out_csv_canonical</code>  
→ output climatology table with canonical naming
</li>

<li>
<code>out_fig</code>  
→ output figure showing the NDVI climatology
</li>

</ul>

<hr>

<h3>Inputs</h3>

<ul>

<li>
Preferred input:
<code>ndvi_period_stats.csv</code>
</li>

<li>
Fallback input:
<code>outputs/cogs/ndvi_{period}_{aoi_id}.tif</code>
</li>

<li>
These rasters are expected to already be valid NDVI composites
(monthly or quarterly depending on what exists)
</li>

</ul>

<hr>

<h3>Goal</h3>

<p>
Build an NDVI <b>climatology</b> from already existing period composites.
</p>

<p>
The idea is:
</p>

<ul>
<li>start from NDVI rasters representing monthly or quarterly periods</li>
<li>extract summary statistics for each period</li>
<li>aggregate these statistics by <b>month of year</b> or <b>quarter of year</b></li>
<li>produce a climatology table and a climatology plot</li>
</ul>

<p>
Important note:
</p>

<p>
This class does <b>not</b> create a new climatology GeoTIFF.
</p>

<p>
The <code>.tif</code> files are only <b>read</b> here in order to compute or reuse statistics.
The actual transformation is:
</p>

<pre>
period NDVI raster(s)
    → per-period NDVI statistics
    → climatology table
    → climatology figure
</pre>

<p>
So the output is a <b>climatology in tabular / plotting form</b>, not a new raster.
</p>

<hr>

<h3>Where the .tif is transformed</h3>

<p>
This is the important part to highlight:
</p>

<ul>

<li>the original <code>.tif</code> files are period composites such as:
<code>ndvi_2021-05_el522.tif</code> or <code>ndvi_2021-Q2_el522.tif</code></li>

<li>they are opened and read pixel-wise only to compute summary statistics</li>

<li>these statistics are then aggregated into a <b>period climatology</b></li>

<li>so the transformation is not:
<ul>
<li><code>.tif → new .tif</code></li>
</ul>
</li>

<li>it is:
<ul>
<li><code>.tif → stats table → climatology CSV + climatology figure</code></li>
</ul>
</li>

</ul>

<p>
If later you want an actual <b>climatology raster</b>, that would require another pipeline
that aggregates pixels across years/months and writes a new GeoTIFF.
This class does not do that.
</p>

<hr>

<h3>Public API</h3>

<p>
<code>run(params)</code>
</p>

<ul>

<li>resolve default input and output paths</li>

<li>load or rebuild period statistics</li>

<li>build the climatology</li>

<li>write CSV outputs</li>

<li>write a climatology figure</li>

</ul>

<p>
Outputs:
</p>

<ul>
<li>climatology CSV</li>
<li>canonical climatology CSV</li>
<li>climatology plot</li>
</ul>

<hr>

<h3>Step 1 — load or rebuild statistics</h3>

<p>
<code>_load_or_build_period_stats(aoi_id, in_stats_csv, allow_fallback)</code>
</p>

<ul>

<li>if the period stats CSV already exists, load it directly</li>

<li>otherwise, if fallback is allowed, rebuild the stats from existing NDVI COG rasters</li>

<li>if neither is possible, raise an error</li>

</ul>

<hr>

<h3>Fallback from COGs</h3>

<p>
<code>_build_period_stats_from_cogs(aoi_id)</code>
</p>

<ul>

<li>look for rasters matching:
<code>ndvi_*_{aoi_id}.tif</code></li>

<li>check that filenames match the expected period naming</li>

<li>compute statistics for each valid raster</li>

<li>store:
<ul>
<li>period</li>
<li>aoi_id</li>
<li>path to raster</li>
<li>NDVI statistics</li>
</ul>
</li>

<li>return a dataframe sorted by AOI and period</li>

</ul>

<hr>

<h3>Stats helper</h3>

<p>
<code>_compute_stats_for_tif(tif_path)</code>
</p>

<ul>

<li>open the NDVI raster with <code>rasterio</code></li>

<li>read the first band</li>

<li>convert NoData values to <code>NaN</code></li>

<li>keep only valid pixels</li>

<li>compute:
<ul>
<li><code>mean_ndvi</code></li>
<li><code>median_ndvi</code></li>
<li><code>p10_ndvi</code></li>
<li><code>p90_ndvi</code></li>
<li><code>std_ndvi</code></li>
<li><code>valid_pixel_ratio</code></li>
<li><code>count_valid_pixels</code></li>
<li><code>count_total_pixels</code></li>
</ul>
</li>

</ul>

<p>
If there are no valid pixels, raise an error.
</p>

<hr>

<h3>Step 2 — build climatology</h3>

<p>
<code>_build_climatology(df_stats, aoi_id)</code>
</p>

<ul>

<li>select rows for the requested AOI</li>

<li>split them into:
<ul>
<li>monthly stats</li>
<li>quarterly stats</li>
</ul>
</li>

<li>if monthly stats exist, build a monthly climatology</li>

<li>otherwise, if only quarterly stats exist, build a quarterly climatology</li>

<li>return:
<ul>
<li>the climatology dataframe</li>
<li>the mode (<code>monthly</code> or <code>quarterly</code>)</li>
</ul>
</li>

</ul>

<hr>

<h3>Monthly climatology</h3>

<p>
<code>_monthly_climatology(df)</code>
</p>

<ul>

<li>convert the period string to a timestamp</li>

<li>extract the month of the year</li>

<li>group all observations by month number</li>

<li>compute climatological values:
<ul>
<li><code>mean_ndvi_clim</code></li>
<li><code>median_ndvi_clim</code></li>
<li><code>n_periods</code></li>
</ul>
</li>

<li>add a readable month label such as <code>Jan</code>, <code>Feb</code>, etc.</li>

</ul>

<p>
So for example:
</p>

<pre>
all January NDVI periods
    → one January climatology value
all February NDVI periods
    → one February climatology value
...
</pre>

<hr>

<h3>Quarterly climatology</h3>

<p>
<code>_quarterly_climatology(df)</code>
</p>

<ul>

<li>extract the quarter number from the period string</li>

<li>group all observations by quarter of year</li>

<li>compute climatological values:
<ul>
<li><code>mean_ndvi_clim</code></li>
<li><code>median_ndvi_clim</code></li>
<li><code>n_periods</code></li>
</ul>
</li>

<li>add labels like <code>Q1</code>, <code>Q2</code>, etc.</li>

</ul>

<hr>

<h3>Plotting</h3>

<p>
<code>_plot(df, out_path, mode)</code>
</p>

<ul>

<li>generate a climatology plot</li>

<li>x-axis is:
<ul>
<li>month if mode is monthly</li>
<li>quarter if mode is quarterly</li>
</ul>
</li>

<li>plot:
<ul>
<li>mean climatological NDVI</li>
<li>median climatological NDVI</li>
</ul>
</li>

<li>save the figure as PNG</li>

</ul>

<hr>

<h3>Outputs</h3>

<ul>

<li>
<code>nvdi_climatology.csv</code>  
→ legacy output name
</li>

<li>
<code>ndvi_climatology.csv</code>  
→ canonical output name
</li>

<li>
<code>ndvi_climatology.png</code>  
→ climatology figure
</li>

</ul>

<p>
Both CSV files contain the same data.
The legacy file is kept for compatibility with previous naming.
</p>

<hr>

<h3>Personal observations</h3>

<ul>

<li>this class is a summary / analytics layer on top of already produced NDVI composites</li>

<li>it reuses previous raster outputs rather than recomputing NDVI from raw bands</li>

<li>the main transformation here is statistical and temporal, not geospatial</li>

<li>important distinction:
<ul>
<li>the raster itself is not transformed into another raster</li>
<li>the raster is transformed into climatological statistics</li>
</ul>
</li>

<li>if a true raster climatology is needed later, that would be another class / pipeline</li>

</ul>

<hr>