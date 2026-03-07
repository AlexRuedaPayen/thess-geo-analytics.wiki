
<hr>

<p><b>_discovery(root):</b></p>

<p><b>Goal:</b> Read all folders in a specific location (for example: "raw/aggregated_{resolution}" in our case) where all preprocessed raster bands (B04, B08, SCR in our case) are stored.</p>

<ul>
<li>reads folder names in root</li>
<li>transforms them into pandas.datetime with standard UTC</li>
<li>ignores files with incorrect datetime format names</li>
<li>restandardizes names</li>
<li>creates a report of all satellite scenes preprocessed together with the category they belong to (grouped by month and quarter)</li>
<li>returns a list of processed metadata for satellite scenes to be considered</li>
</ul>

<br>

<p><b>run_all_timestamps(aggregated_root, max_scenes, enable_cloud_masking, verbose, max_workers, debug):</b></p>

<p><b>Goal:</b> Wrapper in which files to process are listed as jobs and the grid is built before threads start. Passes arguments to <b>_execute_jobs</b>.</p>

<p><b>Legacy workflow:</b></p>

<p>_discover(path) =&gt; list jobs =&gt; _get_target() =&gt; execute_jobs(same arguments)</p>

<br>

<p><b>run_monthly_with_fallback(aggregated_root, max_scenes, min_scenes, fallback, enable_cloud_masking, verbose, max_workers, debug)</b></p>

<p><b>Goal:</b></p>

<ul>
<li>returns a list of jobs to execute per month</li>
<li>if fallback is selected:</li>
<li>analyze which months are not sufficiently populated (less than two jobs in the month)</li>
<li>select the quarter they belong to</li>
<li>for this list of quarters, aggregate all data within the quarter into the job list</li>
<li>we now obtain a mixed list of jobs per month/quarter to run</li>
<li>ensure the target grid is built before threads start (running_get_target)</li>
<li>execute jobs</li>
</ul>

<br>

<p><b>_execute_jobs(jobs, max_scenes, enable_cloud_masking, verbose, max_workers, debug, log_prefixes)</b></p>

<p><b>Goal:</b> For every job, compute NDVI for each satellite scene, then concatenate the results using the NDVI median and output the result for the job.</p>

<p>Logs information and writes metadata (as a JSON file) for easier parallel debugging. Errors are caught and logged so that failures do not interrupt the workflow.</p>

<ul>
<li>creates a result table listing all job states and paths to outputs</li>
<li>separates parallel and sequential execution (using debug or max_workers &lt;= 1)</li>
<li>sequential case =&gt; directly call <b>_process_job</b> (internal function)</li>
<li>parallel case =&gt; default max_workers = 4</li>
<li>loop using ThreadPoolExecutor over the <b>_process_job</b> future list</li>
<li>iterate over each future, catch exceptions, and redirect them to log output to avoid unhandled exceptions and crashes</li>
<li>writes logs in both parallel and sequential execution modes</li>
</ul>

<p><b>_log_status</b> and <b>_log_summary</b> use locks to allow thread-safe log writing from different threads into the same object in the main thread.</p>

<br>

<p><b>_process_job(label, folders)</b></p>

<ul>
<li>if no exception occurs, returns a list containing the job label and paths to written files (.tiff raster and JSON metadata)</li>
<li>if an exception occurs, it is caught and the function returns None while detailing the exception in the log file</li>
<li>wraps <b>self._run_group</b> with the following parameters: label, folders describing the scene, max_scenes, enable_cloud_masking (boolean), and verbose (boolean)</li>
</ul>

<hr>

_run_group(label,folders,max_scenes,max_scenes,enable_cloud_masking,verbose)

Goal : Create for every group (folders that are under the same job label -month or quarter) a NDVI raster for the whole AOI, write this raster and return the raster path, the meta_json_path and some information dictionary for the log dataframes to ingest (using locks)


- max_scenes is used to cap the number of scene analysed (is that really useful? right now not that much as we have sparse density for every job given the disk and CPU/GPU limitations)
- **create the output tiff (very important to define a base)**
- create a list of directory containing all the rasters labeled under their ID + folder paths
- skip all scenes that don't have B04 (red) and B08 (near-infra red : critical)
- store the tiffs into scene (calling _first_tif)
- raise error (which will be catched and written in log dataframe) if no scene has been used : no one had both valid B04 and B08
- define the storage path for output using nomenclature ndvi_{label}_{self.aoi_id}.tif
- define a profile for raster output : its metadata (so that we can read it, fotr instance given that it is tioled for RAM usage optimization)
- initialize the following stats for output raster to check that it has been procesed normally (useful for debug) : global_min; global_max, neg_count, valiud_count... (npote: one of the biggest issue I had was non-negative rasters => this is to make sure that it doesn't happen)

Window/block treatement

- we now use rasterio.windows.trasnform to write by block in the output raster => RAM optimization , this is less RAM expensive so it will work even with very limited RAM)
- loop over all windows in the raster defined in target/profile
- adjust AOI mask to windows
- loop over all scenes (note : we can add TQDM here like in window loop although it didn't work => need to fix this for better CLI-UX)
    - define win_transform : a fucntion that match coordinates of the target window to pixels 
    - initialize numPy matrices the size of the window
     - reproject RED/B04 and NIR/B08 to the correct window : mapping to the correct target CRS and window pixel-to-coordinate -win_trasnform- (expensive operation) => important nodata is np.nan and the resampling is the nearest...
       - use our NDVI processor function to compute NDVI between B04 and B08 bands
     - cloud masking (IMPORTANT) : do the same reprojection procedss, then use our build_invalid_mask_from_scl to write mask clouds as nodata (treadted as invalid)
      - clouds are masked
     - areas outside aoi is masked using also np.nan
     - quits if everything in the scene is NaN











