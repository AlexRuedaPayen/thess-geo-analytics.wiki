<hr>

<h3><code>discovery(root)</code></h3>

<p><b>Goal</b></p>
<p>
Read all folders in a specific location (for example:
<code>raw/aggregated_{resolution}</code>) where all preprocessed raster bands
(<code>B04</code>, <code>B08</code>, <code>SCL</code>) are stored.
</p>

<ul>
  <li>Read folder names in <code>root</code></li>
  <li>Convert folder names to <code>pandas.datetime</code> using standard UTC</li>
  <li>Ignore files with invalid datetime naming formats</li>
  <li>Standardize scene naming</li>
  <li>Create a report of all processed satellite scenes together with their category</li>
  <li>Group categories by <b>month</b> and <b>quarter</b></li>
  <li>Return a list of processed satellite scene metadata for downstream processing</li>
</ul>

<hr>

<h3><code>run_all_timestamps(aggregated_root, max_scenes, enable_cloud_masking, verbose, max_workers, debug)</code></h3>

<p><b>Goal</b></p>
<p>
Wrapper that prepares jobs before processing begins. Files to process are listed as jobs,
and the target grid is built before thread execution. Arguments are then passed to
<code>_execute_jobs</code>.
</p>

<p><b>Legacy workflow</b></p>

<pre>
_discover(path)
    → list jobs
    → _get_target()
    → execute_jobs(...)
</pre>

<hr>

<h3><code>run_monthly_with_fallback(...)</code></h3>

<pre>
run_monthly_with_fallback(
    aggregated_root,
    max_scenes,
    min_scenes,
    fallback,
    enable_cloud_masking,
    verbose,
    max_workers,
    debug
)
</pre>

<p><b>Goal</b></p>

<ul>
  <li>Return a list of jobs to execute per month</li>
  <li>If <code>fallback</code> is enabled:
    <ul>
      <li>Detect months that contain too few scenes (<code>&lt; min_scenes</code>)</li>
      <li>Determine which quarter those months belong to</li>
      <li>Aggregate all scenes within that quarter</li>
    </ul>
  </li>
  <li>Produce a mixed list of jobs containing both <b>monthly</b> and <b>quarterly</b> composites</li>
  <li>Ensure the target grid is built before threads start (<code>running_get_target</code>)</li>
  <li>Execute jobs</li>
</ul>

<hr>

<h3><code>_execute_jobs(...)</code></h3>

<pre>
_execute_jobs(
    jobs,
    max_scenes,
    enable_cloud_masking,
    verbose,
    max_workers,
    debug,
    log_prefixes
)
</pre>

<p><b>Goal</b></p>
<p>
For each job:
</p>

<ul>
  <li>Compute NDVI for each satellite scene</li>
  <li>Combine the results using a median NDVI composite</li>
  <li>Write the output raster</li>
</ul>

<p>
The function also writes metadata (<code>JSON</code>) for easier debugging.
Errors are caught and logged so that processing continues even if a job fails.
</p>

<p><b>Execution workflow</b></p>

<ul>
  <li>Create a result table listing:
    <ul>
      <li>job state</li>
      <li>output paths</li>
    </ul>
  </li>
  <li>Separate execution modes:
    <ul>
      <li><b>Sequential execution</b> when <code>debug = True</code> or <code>max_workers &lt;= 1</code><br>
      → directly call <code>_process_job</code></li>
      <li><b>Parallel execution</b> with default <code>max_workers = 4</code></li>
    </ul>
  </li>
  <li>Use <code>ThreadPoolExecutor</code> to dispatch jobs</li>
  <li>Iterate over job futures and catch exceptions</li>
  <li>Redirect exceptions to logs to prevent unhandled crashes</li>
  <li>Write logs for both execution modes</li>
</ul>

<p>
Logging helpers <code>_log_status</code> and <code>_log_summary</code> use thread locks
to ensure safe logging from multiple threads into a shared object.
</p>

<hr>

<h3><code>_process_job(label, folders)</code></h3>

<ul>
  <li>If successful:
    <ul>
      <li>Return the job label</li>
      <li>Return paths to written files</li>
      <li>Output files include:
        <ul>
          <li><code>.tif</code> raster</li>
          <li><code>.json</code> metadata</li>
        </ul>
      </li>
    </ul>
  </li>
  <li>If an exception occurs:
    <ul>
      <li>The error is caught</li>
      <li>The function returns <code>None</code></li>
      <li>The exception is recorded in the log file</li>
    </ul>
  </li>
  <li>This function wraps the following call:</li>
</ul>

<pre>
self._run_group(
    label,
    folders,
    max_scenes,
    enable_cloud_masking,
    verbose
)
</pre>

<hr>

<h3><code>_run_group(label, folders, max_scenes, enable_cloud_masking, verbose)</code></h3>

<p><b>Goal</b></p>
<p>
For a group of scenes (all folders belonging to the same job label, either a
<b>month</b> or a <b>quarter</b>), compute a full-AOI NDVI composite, write the raster output,
and return:
</p>

<ul>
  <li>raster path</li>
  <li>metadata JSON path</li>
  <li>an information dictionary used by logging dataframes</li>
</ul>

<p>
Thread locks are used when writing to shared logging structures.
</p>

<hr>

<h4>Scene preparation</h4>

<ul>
  <li><code>max_scenes</code> limits the number of scenes used for the composite
  (currently not critical because scene density is low)</li>
  <li>Create the output raster file (base structure)</li>
  <li>Build a list of scene directories with their identifiers</li>
  <li>Discover raster files inside each scene using <code>_first_tif</code></li>
  <li>Skip scenes missing required bands:
    <ul>
      <li><code>B04</code> (Red)</li>
      <li><code>B08</code> (Near Infrared)</li>
    </ul>
  </li>
  <li>If no valid scenes remain:
    <ul>
      <li>Raise an exception</li>
      <li>The error will be logged upstream</li>
    </ul>
  </li>
</ul>

<hr>

<h4>Output raster initialization</h4>

<p>Define output path:</p>

<pre>
ndvi_{label}_{self.aoi_id}.tif
</pre>

<p>Define the raster profile (metadata), including:</p>

<ul>
  <li>CRS</li>
  <li>transform</li>
  <li>tiling configuration</li>
  <li>compression</li>
</ul>

<p>
Tiling is important because it enables block processing and reduces RAM usage.
</p>

<p>Initialize debugging statistics:</p>

<ul>
  <li><code>global_min</code></li>
  <li><code>global_max</code></li>
  <li><code>neg_count</code></li>
  <li><code>valid_count</code></li>
</ul>

<p>
These statistics help detect abnormal outputs, for example NDVI rasters containing
only positive values.
</p>

<hr>

<h4>Window / block processing</h4>

<p>
The raster is processed in windows (tiles) using <code>rasterio.windows.transform</code>.
This significantly reduces RAM usage and allows the pipeline to run on machines
with limited memory.
</p>

<p><b>Processing workflow</b></p>

<ul>
  <li>Iterate over all windows in the output raster</li>
  <li>Adjust the AOI mask to match the current window</li>
  <li>For each window:
    <ul>
      <li>Loop over all scenes</li>
      <li>Optional improvement: add <code>tqdm</code> progress bars for scene iteration</li>
      <li>Compute <code>win_transform</code>, which maps window pixels to geographic coordinates</li>
      <li>Create NumPy arrays sized to the current window</li>
      <li>Reproject the following bands:
        <ul>
          <li><code>B04</code> (Red)</li>
          <li><code>B08</code> (Near Infrared)</li>
        </ul>
      </li>
      <li>Reprojection maps source rasters to the target CRS and window coordinates</li>
      <li>Use nearest-neighbour resampling</li>
      <li>Use <code>np.nan</code> as nodata</li>
      <li>Compute NDVI using the NDVI processor function</li>
    </ul>
  </li>
</ul>

<hr>

<h4>Cloud masking</h4>

<ul>
  <li>Reproject the <code>SCL</code> band</li>
  <li>Build an invalid mask using <code>build_invalid_mask_from_scl()</code></li>
  <li>Convert cloud pixels to <code>np.nan</code></li>
  <li>Apply AOI masking to remove pixels outside the study area</li>
  <li>If the entire scene window contains only <code>NaN</code> values, skip that scene contribution</li>
</ul>

<hr>

<h4>NDVI compositing</h4>

<ul>
  <li>Push each scene NDVI result into a list for the current group (job)</li>
  <li>Compute the median NDVI from the scene stack</li>
  <li>This is done <b>after</b> computing NDVI per scene, rather than computing NDVI from median <code>B04</code>/<code>B08</code> values</li>
  <li>This reduces imprecision, since the histograms of <code>B04</code> and <code>B08</code> can have very different shapes</li>
</ul>

<hr>

<h4>Warning handling</h4>

<p>
The warning <code>All-NaN slice encountered</code> is filtered for now, but should be
reviewed more carefully in the long term.
</p>

<p>This warning can arise in several valid situations:</p>

<ul>
  <li>all scenes are cloudy</li>
  <li>the area is outside the AOI</li>
  <li>all pixels are masked</li>
  <li>reprojection created empty coverage</li>
  <li>cloud masking removed everything</li>
</ul>

<hr>

<h4>Window statistics and output writing</h4>

<ul>
  <li>Extract valid pixels from the window</li>
  <li>Compute per-window statistics such as:
    <ul>
      <li><code>negative_count</code></li>
      <li><code>valid_count</code></li>
    </ul>
  </li>
  <li>Aggregate those statistics across all processed windows</li>
  <li>Write each window/block to disk using <code>float32</code> as the NDVI raster data type</li>
</ul>

<hr>

<h4>Overviews</h4>

<p>
Build overviews for QGIS or other GIS software zoom visualization.
They are not required immediately, but may become useful later.
</p>

<ul>
  <li>Overview levels: <code>2</code>, <code>4</code>, <code>8</code>, <code>16</code></li>
  <li>Resampling method: <code>nearest</code></li>
</ul>

<hr>

<h4>Final metadata aggregation</h4>

<p>
Once all blocks have been processed, metadata is fully aggregated and written.
This is essential for logging and debugging.
</p>

<p>Typical final metrics include:</p>

<ul>
  <li><code>ndvi_min</code></li>
  <li><code>ndvi_max</code></li>
  <li>share of negative NDVI pixels</li>
  <li>valid pixel counts</li>
</ul>

<p>
These outputs help verify that the raster was processed correctly and make
debugging much easier.
</p>

<hr>