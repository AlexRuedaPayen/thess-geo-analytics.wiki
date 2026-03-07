<hr>

<h3>Parameters</h3>

<ul>

<li>
<code>aoi_path</code>  
→ path to a GeoJSON object defining the AOI used for clipping and masking.  
The AOI must be aligned with the raster CRS.
</li>

<li>
<code>aoi_id</code>  
→ identifier for the AOI currently being processed.  
Example: Thessaloniki uses <code>EL522</code>  
(personal note: <code>EL</code> stands for Elláda / Greece).
</li>

<li>
<code>aggregated_root</code>  
→ root directory containing all input data.
</li>

<li>
<code>strategy</code>  
→ choose between:
<ul>
<li><code>timestamp</code></li>
<li><code>monthly</code> (recommended)</li>
</ul>

<p>
Personal observation:
</p>

<ul>
<li><code>timestamp</code> mode has not been tested yet</li>
<li>it also does not match the preprocessing goal, which is to build a gentle time series with roughly equidistributed observations</li>
<li>timestamp mode might be more useful for AOIs with less sunshine where monthly aggregation becomes difficult</li>
</ul>

</li>

<li>
<code>fallback_to_quarterly</code>  
→ if monthly data is too sparse, aggregate those months into a quarterly composite  
(default: <code>True</code>)
</li>

<li>
<code>enable_cloud_masking</code>  
→ whether cloudy pixels (defined in <code>CloudMasker</code>) should be treated as invalid data  
(these are later stored as such in <code>NdviProcessor</code>)
</li>

</ul>

<hr>

<h3>Inputs</h3>

<ul>

<li>
<code>aggregated_root</code> must contain folders named after timestamps  
(each folder corresponds to one scene)
</li>

<li>
Each folder represents aggregated tiles covering the AOI
</li>

<li>
Each scene folder should contain:
<ul>
<li><code>B04.tif</code> or <code>B04_{resolution}.tif</code></li>
<li><code>B08.tif</code> or <code>B08_{resolution}.tif</code></li>
<li>optionally <code>SCL.tif</code> or <code>SCL_{resolution}.tif</code></li>
</ul>
</li>

<li>
Folders not respecting this structure will be ignored.
</li>

</ul>

<hr>

<h3>Assumptions</h3>

<ul>

<li>
At least ~95% of the AOI defined in <code>aoi_path</code> is covered by the available raster tiles.
</li>

</ul>

<hr>

<h3>Outputs</h3>

<ul>

<li>
<code>&lt;root&gt;/outputs/cogs/ndvi-{period}_{aoiID}.tif</code>  
→ output raster covering the AOI
<ul>
<li>area outside the AOI is clipped to NoData</li>
<li>cloudy pixels are converted to NoData (if SCL is available)</li>
<li>NDVI is stored as a single raster band</li>
</ul>
</li>

<li>
<code>&lt;root&gt;/metadata/ndvi-{period}_{aoiID}.json</code>  
→ metadata describing the NDVI aggregation
<ul>
<li>output raster path</li>
<li>scenes used</li>
<li>scenes skipped (missing data, errors, invalid assumptions, etc.)</li>
<li>NDVI minimum value</li>
<li>NDVI maximum value</li>
<li>share of negative NDVI values (range 0–1, not percent)</li>
</ul>
</li>

<li>
<code>&lt;root&gt;/metadata/ndvi_aggregated_composites_status.csv</code>  
→ processing status for every aggregation period
</li>

<li>
<code>&lt;root&gt;/metadata/ndvi_aggregated_composites_summary.csv</code>  
→ summary of failed periods with associated error messages
</li>

</ul>

<p>
Personal note:
</p>

<p>
It might be better to create a table listing individual scenes and the reason they failed to aggregate into NDVI,
rather than only reporting errors at the period level.
</p>

<hr>

<h3>Validation</h3>

<ul>

<li>
Check  
<code>&lt;root&gt;/metadata/ndvi_aggregated_composites_summary.csv</code>  
to identify processing errors.
</li>

<li>
Inspect  
<code>&lt;root&gt;/metadata/ndvi-{period}_{aoiID}.json</code>  
to verify the NDVI distribution:
<ul>
<li>minimum value</li>
<li>maximum value</li>
<li>share of negative NDVI</li>
</ul>
</li>

</ul>

<p>
Personal observation:
</p>

<p>
This is important because an earlier bug produced NDVI rasters containing only non-negative values.
</p>

<hr>
