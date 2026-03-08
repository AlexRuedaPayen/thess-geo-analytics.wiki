<hr>

<h3>Parameters</h3>

<ul>

<li>
<code>ndvi_dir</code>  
→ directory containing the NDVI anomaly raster time series
</li>

<li>
<code>pattern</code>  
→ glob-style pattern used to match the time-series files  
(personal note: this looks a bit messy right now and will probably be changed in a later version)
</li>

<li>
<code>aoi_id</code>  
→ identifier of the AOI currently processed
</li>

<li>
<code>out_path</code>  
→ path to the output multi-band raster
</li>

<li>
<code>diagnostics_csv</code>  
→ path to the diagnostics / logging CSV
</li>

<li>
<code>tile_height</code> (default: <code>512</code>)  
→ height of the processing tiles
</li>

<li>
<code>tile_width</code> (default: <code>512</code>)  
→ width of the processing tiles
</li>

<li>
<code>tile_workers</code>  
→ reserved for future parallel tile processing  
(personal note: not really used yet in the current serial implementation)
</li>

</ul>

<hr>

<h3>Goal</h3>

<p>
Encode a raster NDVI anomaly time series into a single multi-band raster.
</p>

<p>
The output raster contains <b>7 bands</b>, corresponding to the 7 features currently defined in
<code>geo.NdviFeatureExtractor</code>.
</p>

<p>
The idea is to summarize the temporal behaviour of NDVI anomalies at pixel level while keeping the spatial raster structure.
Time is explicitly taken into account here.
</p>

<p>
This should make it possible to characterize vegetation dynamics such as:
</p>

<ul>

<li>disturbed / disaster areas</li>
<li>revegetalized areas</li>
<li>steadily declining areas</li>
<li>sensitive or unstable areas</li>

</ul>

<hr>

<h3>Main idea</h3>

<p>
Instead of keeping a long stack of anomaly rasters through time, this pipeline encodes the temporal signal of each pixel into a smaller feature vector.
</p>

<p>
So roughly:
</p>

<pre>
NDVI anomaly raster time series
    → per-pixel temporal features
    → one 7-band raster
</pre>

<hr>

<h3>Diagnostics / logging</h3>

<p>
A diagnostics table is built during execution and written to:
</p>

<pre>
pixel_features_diagnostics.csv
</pre>

<p>
This acts as a lightweight pipeline log.
</p>

<p>
The goal is to record whether each main step behaved as expected.
</p>

<p>
Typical logged steps:
</p>

<ul>

<li><code>discover_cogs</code></li>

<li><code>timestamps</code></li>

<li><code>inspect_first_cog</code></li>

<li><code>pipeline</code></li>

</ul>

<p>
If an exception occurs, it is caught and written to the diagnostics CSV.
</p>

<p>
Personal note: this is useful because this pipeline does several file and raster operations in sequence, so having a persistent trace helps debugging.
</p>

<hr>

<h3>Pipeline</h3>

<p>
This is the central workflow of the class.
</p>

<ul>

<li>resolve the NDVI anomaly directory lazily</li>

<li>discover anomaly rasters matching the requested pattern and AOI</li>

<li>parse timestamps from raster filenames  
(monthly or quarterly labels, so this also checks that naming is consistent enough)</li>

<li>sort rasters chronologically</li>

<li>inspect the first COG to extract spatial metadata:
<ul>
<li>profile</li>
<li>height</li>
<li>width</li>
<li>nodata</li>
</ul>
</li>

<li>prepare the output raster profile:
<ul>
<li><code>nodata = -9999.0</code>  
(personal note: consistent with the rest of the code, but still hardcoded)</li>
<li><code>dtype = float32</code>  
(same remark: safe and standard, but hardcoded)</li>
<li><code>count = 7</code>  
→ current feature dimensionality  
(personal note: this could probably become a parameter in future iterations)</li>
<li><code>compress = "deflate"</code></li>
<li>optional tiling if raster dimensions allow it</li>
</ul>
</li>

<li>create the <code>NdviFeatureExtractor</code></li>

<li>open all anomaly rasters</li>

<li>subdivide the raster into tiles</li>

<li>for each tile:
<ul>
<li>read the corresponding block in every anomaly raster</li>
<li>stack them through time</li>
<li>replace NoData with <code>NaN</code></li>
<li>if everything is invalid, fill the feature tile with <code>NaN</code></li>
<li>otherwise compute the 7 temporal features using <code>NdviFeatureExtractor</code></li>
<li>replace <code>NaN</code> with output NoData</li>
<li>write the 7 bands of the feature tile to the output raster</li>
</ul>
</li>

<li>close all sources</li>

<li>write success or failure to diagnostics CSV</li>

</ul>

<hr>

<h3>Discovery of anomaly COGs</h3>

<p>
The pipeline starts by locating all anomaly rasters matching:
</p>

<pre>
ndvi_anomaly_*.tif
</pre>

<p>
Then it filters them:
</p>

<ul>

<li>exclude climatology rasters</li>

<li>exclude files that do not match the anomaly naming convention</li>

<li>optionally restrict to a given AOI ID</li>

</ul>

<p>
If no rasters remain after filtering, the pipeline stops with an error.
</p>

<hr>

<h3>Timestamp parsing</h3>

<p>
Timestamps are extracted from filenames using:
</p>

<pre>
parse_cog_timestamp(path)
</pre>

<p>
Monthly labels are converted directly.
Quarterly labels are converted to representative mid-quarter dates.
</p>

<p>
This allows chronological sorting of the anomaly stack.
</p>

<p>
Personal note: this is important because the feature extraction uses the time direction, not just the stack order.
</p>

<hr>

<h3>Inspect first COG</h3>

<p>
The first anomaly raster is used to extract the spatial metadata of the whole series:
</p>

<ul>

<li>profile</li>
<li>height</li>
<li>width</li>
<li>nodata</li>
</ul>

<p>
The assumption is that all rasters in the time series share the same spatial grid.
</p>

<p>
Personal note: this is expected, but like elsewhere in the project, it would be even safer to validate it explicitly.
</p>

<hr>

<h3>Prepare output raster</h3>

<p>
The output raster keeps the same spatial footprint as the anomaly rasters, but changes the content:
</p>

<ul>

<li>same grid</li>
<li>same extent</li>
<li>same CRS</li>
<li>7 output bands instead of 1</li>
</ul>

<p>
Each band represents one temporal feature extracted from the anomaly time series.
</p>

<p>
The profile is updated so that the output raster is:
</p>

<ul>

<li><code>float32</code></li>
<li><code>count = 7</code></li>
<li><code>nodata = -9999.0</code></li>
<li><code>compress = "deflate"</code></li>
</ul>

<p>
If dimensions are large enough, tiling is enabled with small internal blocks.
</p>

<hr>

<h3>Tiled feature computation</h3>

<p>
The raster is processed tile by tile.
</p>

<p>
This avoids loading the full raster stack into memory at once.
</p>

<p>
For each tile:
</p>

<ul>

<li>determine tile bounds</li>

<li>create a 3D array:
<pre>(time, tile_height, tile_width)</pre>
</li>

<li>read the corresponding tile in every anomaly raster</li>

<li>convert NoData to <code>NaN</code></li>

<li>stack all tiles across time</li>

<li>if no finite value exists:
<ul>
<li>fill output features with <code>NaN</code></li>
</ul>
</li>

<li>otherwise:
<ul>
<li>compute the temporal features with <code>NdviFeatureExtractor</code></li>
</ul>
</li>

<li>replace <code>NaN</code> with output NoData</li>

<li>write the 7 feature bands to the output raster for that tile</li>

</ul>

<hr>

<h3>Output</h3>

<p>
The final output is a raster such as:
</p>

<pre>
pixel_features_7d_{aoi}.tif
</pre>

<p>
This raster contains 7 bands of pixel-wise temporal features derived from the NDVI anomaly time series.
</p>

<p>
In parallel, a diagnostics CSV is also written.
</p>

<hr>

<h3>Personal notes / criticism</h3>

<ul>

<li>the pattern system is a bit messy right now and could be cleaner</li>

<li>the NoData value and output dtype are hardcoded, which is practical but not ideal</li>

<li>the current number of features (7) is also hardcoded, even though it reflects the current extractor design</li>

<li><code>tile_workers</code> is there but not really used yet — current implementation is serial</li>

<li>the code assumes all anomaly rasters are spatially aligned</li>

<li>the diagnostics CSV is simple, but honestly quite useful for debugging the pipeline</li>

</ul>

<hr>
<hr>

<h3>Tile size trade-off</h3>

<p>
The tile size is controlled by the parameters:
</p>

<ul>
<li><code>tile_height</code></li>
<li><code>tile_width</code></li>
</ul>

<p>
By default both are set to <code>512</code>.
</p>

<p>
These parameters determine how much of the raster is processed in memory at once.
</p>

<p>
Smaller tiles reduce memory usage but increase the number of I/O operations.  
Larger tiles reduce disk access overhead but require more RAM because more data from the time series stack must be loaded simultaneously.
</p>

<p>
Personal note: to improve computation time we might do a trade-off with larger windows depending on:
</p>

<ul>
<li>the number of timestamps in the anomaly time series</li>
<li>the available RAM on the machine running the pipeline</li>
</ul>

<p>
For long time series, keeping tiles relatively small is safer.  
For shorter series and machines with more memory, increasing the tile size could improve overall performance.
</p> 
<h3>Summary</h3>

<p>
This pipeline takes a NDVI anomaly raster time series and compresses its temporal behaviour into a single multi-band raster.
</p>

<p>
So the main transformation is:
</p>

<pre>
NDVI anomaly rasters through time
    → temporal feature extraction per pixel
    → one 7-band raster
</pre>

<p>
It is basically a bridge between geospatial raster processing and time-series feature engineering.
</p>

<hr>