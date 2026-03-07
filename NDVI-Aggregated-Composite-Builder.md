<hr>

<p><b>_discovery(root):</b></p>

<p><b>Goal :</b> read all folder in a specific location like ("raw/aggregated_{resolution}" in our specific case) where all preprocessed raster bands (B04, B08, SCR in our specific case) are stored.</p>

<ul>
<li>reads foldernames in root</li>
<li>transform them in pandas.datetime with standard UTC</li>
<li>ignores files with incorrect datetime format name</li>
<li>restandardize names</li>
<li>creates a report of all satellite scenes preprocessed together with category they belong to (which we are going to group them in : month and quarter)</li>
<li>returns list of processed metainfo on satellite scene preprocessed to be considered</li>
</ul>

<br>

<p><b>run_all_timestamps(aggregated_root, max_scenes, enable_cloud_masking, verbose, max_worker, debug):</b></p>

<p><b>Goal:</b> wrapper in which files to process are listed as jobs and grid is built before threads start. Pass arguments to <b>_execute_jobs</b>.</p>

<p><b>===> legacy</b></p>

<p>_discover(path) => list job => _get_target() => execute_jobs(same_arguments)</p>

<br>

<p><b>run_monthly_with_fallback(aggregated_root, max_scenes, min_scenes, fallback, enable_cloud_masking, verbose, max_workers, debug)</b></p>

<p><b>Goal :</b></p>

<ul>
<li>returns list of jobs to execute per months</li>
<li>if fallback selected</li>
<li>analyse which months are not populated enough (less than two job on the month)</li>
<li>then select the quarter they belong to</li>
<li>then for this list of quarter, aggregate all data within the quarter into the job list for the quarter</li>
<li>we have now the list of jobs per month/quarter (mixed) to run</li>
<li>ensure target grid is built before threads start (running_get_target)</li>
<li>execute jobs</li>
</ul>

<br>

<p><b>_execute_jobs(jobs, max_scenes, enable_cloud_masking, verbose, max_workers, debug, log_prefixs)</b></p>

<p><b>Goal:</b> for every job, will compute NDVI for every satellite scene and then concatenate the result using NDVI median, and output the result for the job.</p>

<p>Will print log info as well, and metadata (as a JSON file) for easy parallel debugging (catching errors, so an error is a pass).</p>

<ul>
<li>create a result table listing all jobs state and path for outputs</li>
<li>separate parallel and sequential cases (using debug or max_workers &lt;= 1)</li>
<li>sequential case =&gt; call directly <b>_process_job</b> (internal function)</li>
<li>parallel case =&gt; default max_worker = 4</li>
<li>loop using ThreadPoolExecutor over <b>_process_job</b> future list</li>
<li>loop over each future and catch exception and redirect exception to a log output to avoid unhandled exceptions and crashes</li>
<li>write logs (in both parallel and sequential execution)</li>
</ul>

<p><b>_log_status</b> and <b>_log_summary</b> use locks to allow thread-safe log writing from different threads into the same object in the main thread.</p>

<br>

<p><b>_process_job(label, folders)</b></p>

<ul>
<li>if no exception returns a list of the job label and paths of written files (.tiff raster and JSON metadata)</li>
<li>if exception, catch it and returns none while detailing exception in the log file</li>
<li>wraps <b>self._run_group</b> for the label, folders describing the scene, max_scenes, enable_cloud_masking boolean and verbose boolean</li>
</ul>

<hr>

