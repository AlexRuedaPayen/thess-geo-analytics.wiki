_discovery(root):

Goal : read all folder in a specific location like  ("raw/aggregated_{resolution}" in our speciifc case)  where all preprocessed raster bands (B04,B08,SCR in our speciifc case) stored 

- reads foldernames in root
- transform them in pandas.datetime with standrad utc
- ignores files with incorrect datetime format name
- restandardize names
- creates a report of all satellite scenes preprocessed togteher with catgeory they belong to (which we are going to group them in : month and quarter)

returns list of processed metainfo on satellite scene preprocessed to be considered

run_all_timestamps(aggregated_root,max_scenes,enable_cloud_masking,verbose,max_worker,debug):

Goal: wrapper in which files to process are listed as jobs and grid is built before threads starts
Pass on argument to _execute_jobs

===> legacy


_discover(path) => list job> => _get_target() => execute_jobs(same_arguments)



run_monthly_with_fallback(aggregated_root,max_scenes,min_scenes,fallback,enable_ècloud_masling,verbose,max_workers,debug)

Goal : 
- returns list of jobs to execute per months, 
- if fallback selected 
    - analsye which months are not populated enough (less than two job on the month)
    - then select the quarter they belong to
    - then for this list of quarter, aggregate all data within the quartier into the job list for the quarter
- we have now the list of jobs per month/quarter (mixed) to run
- nsure target grid is built before threads start (running_get_target)
- execute jobs




_execute_jobs(jobs, max_scenes, enable_cloud_masking, verbose, max_workers, debug, log_prefixs)

Goal:
for every job, willcompute NDVI for every satelite scenes and then concatenate the result using NDVI median, and output the result for the job.
Will print log info as well, and metadata (as a JSON file) for easy parallel debugging (catching errors, so an error is a pass)


- create a result table listing all jobs state and path for outputs
- separate parallel and seuential cases (using debug or max_workers<=1)
    - sequential case => call directly _process_job -internal function-
    - parallel case => default max_worker = 4 => loop using ThreadPoolExecutor over _process_job future list => loop over each future and catch exception and redirect exception to a log ouput to avoid inhandles exceptions and crashes
- write logs (in both parallel and sequential execution)


_log_status and _log_smmary => use locks to allow thread-safe log writting from different threads into the same object in the main thread

_process_job(label, folders)
- if no exception returns a list of the job label and paths of written files (.tiff raster and JSON metadata)
- if exception, catch it and returns none while detailing excpetion in the log file
- wrapps self._tun_grioup for the label, folders describing teh scene, max_scenes, enable_cloud_masking boolean and verbose boolean


