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
<li>Ignore files with invalid datetime naming format</li>
<li>Standardize scene naming</li>
<li>Create a report of all satellite scenes processed together with their category</li>
<li>Categories are grouped by <b>month</b> and <b>quarter</b></li>
<li>Return a list of processed satellite scene metadata to be considered downstream</li>
</ul>


<hr>

<h3><code>run_all_timestamps(aggregated_root, max_scenes, enable_cloud_masking, verbose, max_workers, debug)</code></h3>

<p><b>Goal</b></p>
<p>
Wrapper that prepares jobs before processing begins.  
Files to process are listed as jobs and the target grid is built before thread execution.
Arguments are then passed to <code>_execute_jobs</code>.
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

<code>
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
</code>

<p><b>Goal</b></p>

<ul>
<li>Return a list of jobs to execute per month</li>

<li>If <code>fallback</code> is enabled:</li>

<ul>
<li>Detect months that contain too few scenes (<code>&lt; min_scenes</code>)</li>
<li>Determine which quarter those months belong to</li>
<li>Aggregate all scenes within that quarter</li>
</ul>

<li>Result: a mixed list of jobs containing both <b>monthly</b> and <b>quarterly</b> composites</li>

<li>Ensure the target grid is built before threads start (<code>running_get_target</code>)</li>

<li>Execute jobs</li>
</ul>


<hr>

<h3><code>_execute_jobs(...)</code></h3>

<code>
_execute_jobs(
jobs,
max_scenes,
enable_cloud_masking,
verbose,
max_workers,
debug,
log_prefixes
)
</code>

<p><b>Goal</b></p>

<p>
For each job:
</p>

<ul>
<li>Compute NDVI for each satellite scene</li>
<li>Combine the results using the <b>NDVI median composite</b></li>
<li>Write the output raster</li>
</ul>

<p>
The function also writes metadata (<code>JSON</code>) for easier debugging.
Errors are caught and logged so that processing continues even when a job fails.
</p>

<p><b>Execution workflow</b></p>

<ul>

<li>Create a result table listing:
<ul>
<li>job state</li>
<li>output paths</li>
</ul>
</li>

<li>Separate execution modes:</li>

<ul>
<li><b>Sequential execution</b>  
<pre>
debug = True
or
max_workers <= 1
</pre>
→ Directly call <code>_process_job</code>
</li>

<li><b>Parallel execution</b>  
Default <code>max_workers = 4</code>
</li>

</ul>

<li>Use <code>ThreadPoolExecutor</code> to dispatch jobs</li>

<li>Iterate over job futures and catch exceptions</li>

<li>Redirect exceptions to logs to prevent crashes</li>

<li>Write logs for both execution modes</li>

</ul>

<p>
Logging helpers <code>_log_status</code> and <code>_log_summary</code>
use thread locks to ensure safe logging from multiple threads into a shared object.
</p>


<hr>

<h3><code>_process_job(label, folders)</code></h3>

<ul>

<li>If successful:
<ul>
<li>Return job label</li>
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

<li>This function wraps the call to:</li>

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
For a group of scenes (all folders belonging to the same job label
— either <b>month</b> or <b>quarter</b>), compute a full AOI NDVI composite,
write the raster output, and return:
</p>

<ul>
<li>raster path</li>
<li>metadata JSON path</li>
<li>information dictionary used for logging dataframes</li>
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

<ul>

<li>Define output path:</li>

<pre>
ndvi_{label}_{self.aoi_id}.tif
</pre>

<li>Define raster <b>profile</b> (metadata):</li>

<ul>
<li>CRS</li>
<li>transform</li>
<li>tiling configuration</li>
<li>compression</li>
</ul>

<li>Tiling is important because it enables <b>block processing</b> and
reduces RAM usage.</li>

<li>Initialize statistics used for debugging:</li>

<ul>
<li><code>global_min</code></li>
<li><code>global_max</code></li>
<li><code>neg_count</code></li>
<li><code>valid_count</code></li>
</ul>

<li>This helps detect abnormal outputs (for example NDVI rasters containing only positive values).</li>

</ul>


<hr>

<h4>Window / block processing</h4>

<p>
The raster is processed in <b>windows (tiles)</b> using
<code>rasterio.windows.transform</code>.  
This significantly reduces RAM usage and allows the pipeline to run
on machines with limited memory.
</p>

<p><b>Processing workflow</b></p>

<ul>

<li>Iterate over all windows in the output raster</li>

<li>Adjust the AOI mask to match the current window</li>

<li>For each window:</li>

<ul>

<li>Loop over all scenes</li>

<li>(Optional improvement: add <code>tqdm</code> progress bars for scene iteration)</li>

<li>Compute <code>win_transform</code>  
→ mapping between window pixels and geographic coordinates</li>

<li>Create NumPy arrays sized to the window</li>

<li>Reproject bands:</li>

<ul>
<li><code>B04</code> (Red)</li>
<li><code>B08</code> (Near Infrared)</li>
</ul>

<li>Reprojection maps source rasters to the target CRS and window coordinates</li>

<li>Use nearest-neighbour resampling</li>

<li>Use <code>np.nan</code> as nodata</li>

</ul>

<li>Compute NDVI using the NDVI processor function</li>

</ul>


<hr>

<h4>Cloud masking</h4>

<ul>

<li>Reproject the <code>SCL</code> band</li>

<li>Build an invalid mask using:
<code>build_invalid_mask_from_scl()</code></li>

<li>Cloud pixels are converted to <code>np.nan</code></li>

<li>AOI masking is applied to remove pixels outside the study area</li>

<li>If the entire scene window contains only <code>NaN</code> values, the scene contribution is skipped</li>


</ul>

- NDVI result are ushed into a list of all scenes in the group (the job)
- then a median of NDVI is computed (once NDVI is computed instead of taking median of B04/B08 and computing the final NDVI => less impresision as hidtogram of both can have completeley different shapes)
- warning filtered but we'll need to analyze that in the long run (All-NaN slice encountered) can arise ijn the follwoing context : 
    - all scenes are cloudy
    - the area is outside the AOI
     - all pixels are masked
     - reprojection created empty coverage (this one is fuzzy for me right now)
      - cloud masking removed everything
- get valid pixels, compute stats on them on the window (negative_count, valid_count) to aggregate the pixel for every window
- write winodw/blmock to disk (using np?float32 for NDVI type band type)
- build ovberviews for QGiS or other GiS software zoom featuers : not used at this point but could be in the future : use x2, x3, x8, x16 with nearest resampling


once each bnlock has been processed: 
metadataa have been aggregated (essential for log and debugging) and then info are written (essentil to know : ndvi_min, ndvi_max the share of negative ndvi etc.)

<hr>


