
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