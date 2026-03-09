<h1>Current Parameterization</h1>

<p>
This page summarizes how parameterization currently works in the project and why the
entrypoints are parameterized the way they are.
</p>

<p>
The goal of the current design is pragmatic:
</p>

<ul>
<li>keep the normal run simple through one YAML file</li>
<li>allow lighter or heavier behaviour through <code>mode</code></li>
<li>keep deployment/runtime concerns outside the code through environment variables</li>
<li>allow fast experimentation and debugging through CLI overrides</li>
</ul>

<hr>

<h2>1. Current Parameter Sources</h2>

<p>
Parameters currently come from three layers:
</p>

<ul>
<li><b><code>config/pipeline.thess.yaml</code></b> — main user-facing configuration</li>
<li><b>environment variables</b> — runtime and deployment defaults</li>
<li><b>CLI arguments</b> — ad hoc overrides in entrypoints</li>
</ul>

<p>
In practice, the usual precedence is:
</p>

<pre>
YAML → mode adjustments → environment variables → CLI overrides
</pre>

<p>
This is not yet perfectly uniform across all entrypoints, but this is the current implementation style.
</p>

<hr>

<h2>2. Why EntryPoints Are Parameterized This Way</h2>

<p>
The entrypoints are parameterized in a mixed way on purpose.
</p>

<h3>Why not YAML only?</h3>

<p>
Because some actions are operational rather than structural.
For example:
</p>

<ul>
<li>running a step in debug mode</li>
<li>temporarily limiting worker count</li>
<li>recomputing climatology</li>
<li>forcing a specific output path</li>
<li>testing a different AOI path or input folder</li>
</ul>

<p>
These are often one-off execution choices and should not always require editing the main config file.
</p>

<h3>Why not CLI only?</h3>

<p>
Because the pipeline is meant to be reproducible.
The YAML provides a stable project configuration that can be reused across runs,
shared in Docker, and versioned in Git.
</p>

<h3>Why keep environment variables?</h3>

<p>
Because deployment and infrastructure settings do not belong in the scientific pipeline config.
For example:
</p>

<ul>
<li>credentials</li>
<li>data lake root</li>
<li>bucket names</li>
<li>worker overrides in containerized environments</li>
</ul>

<p>
So the current design is intentionally split:
</p>

<ul>
<li><b>YAML</b> = what the pipeline is supposed to do</li>
<li><b>env</b> = where and how it runs</li>
<li><b>CLI</b> = quick run-time overrides</li>
</ul>

<hr>

<h2>3. Main YAML Configuration</h2>

<pre>
mode: "deep"
debug: false

region: "Thessaloniki"
aoi_id: "el522"

pipeline:
  date_start: "2023-01-01"
  # date_end: "2021-12-31"

raster:
  resolution: 20

scene_catalog:
  cloud_cover_max: 20.0
  max_items: 3000
  full_cover_threshold: 0.95
  n_anchors: 18
  window_days: 21
  collection: "sentinel-2-l2a"

assets_manifest:
  max_scenes: null
  upload_to_gcs: false

ndvi_composites:
  min_scenes_per_month: 2
  fallback_to_quarterly: true
  upload_to_gcs: false

timestamps_aggregation:
  merge_method: "first"
  resampling: "nearest"
  nodata: 0.0

ndvi_composites:
  min_scenes_per_month: 2
  fallback_to_quarterly: true
  upload_to_gcs: false
  strategy: "monthly"
  max_scenes_per_period: null
  cloud_masking: true
</pre>

<hr>

<h2>4. Important Note About the Current YAML</h2>

<p>
The YAML currently contains the key <code>ndvi_composites</code> twice.
</p>

<p>
In practice, duplicate YAML keys should be avoided. The effective configuration is the second block,
which overrides the first one.
</p>

<p>
So the current effective block is:
</p>

<pre>
ndvi_composites:
  min_scenes_per_month: 2
  fallback_to_quarterly: true
  upload_to_gcs: false
  strategy: "monthly"
  max_scenes_per_period: null
  cloud_masking: true
</pre>

<hr>

<h2>5. Top-Level Fields</h2>

<h3>mode</h3>

<p>
Controls whether the pipeline runs in:
</p>

<ul>
<li><b><code>deep</code></b> — full / production-like mode</li>
<li><b><code>dev</code></b> — lighter development mode with internal caps</li>
</ul>

<p>
Current run:
</p>

<pre>
mode: "deep"
</pre>

<h3>debug</h3>

<p>
Global debug flag. Some entrypoints also expose debug through CLI or env overrides.
</p>

<h3>region</h3>

<p>
Human-readable region name used to derive the AOI.
</p>

<h3>aoi_id</h3>

<p>
Short identifier used in filenames and output selection.
</p>

<hr>

<h2>6. Mode Handling</h2>

<p>
Mode logic is implemented in:
</p>

<pre>
thess_geo_analytics.core.mode_settings.ModeSettings
</pre>

<h3>Deep mode</h3>

<p>
Deep mode is mostly pass-through:
</p>

<ul>
<li>scene catalog values are preserved</li>
<li>asset manifest values are preserved</li>
<li>NDVI composite values are preserved</li>
<li>band resolution remains the configured one</li>
</ul>

<h3>Dev mode</h3>

<p>
Dev mode clamps values to make the workflow lighter and safer for local development.
Examples:
</p>

<ul>
<li>limits search volume</li>
<li>limits scene counts</li>
<li>limits downloads</li>
<li>forces 20 m band resolution</li>
<li>disables uploads</li>
<li>uses lower worker defaults</li>
</ul>

<p>
So in short:
</p>

<pre>
deep = keep YAML values
dev  = clamp values for a smaller run
</pre>

<hr>

<h2>7. Meaning of Each YAML Block</h2>

<h3>pipeline</h3>

<p>
Contains cross-step temporal configuration.
</p>

<ul>
<li><b><code>date_start</code></b> — earliest acquisition date included in the run</li>
<li><b><code>date_end</code></b> — optional explicit end date, currently commented out</li>
</ul>

<h3>raster</h3>

<p>
Controls the target raster grid.
</p>

<ul>
<li><b><code>resolution</code></b> — target raster resolution in metres</li>
</ul>

<p>
Current run uses:
</p>

<pre>
20
</pre>

<h3>scene_catalog</h3>

<p>
Controls STAC search and scene selection.
</p>

<ul>
<li><b><code>cloud_cover_max</code></b> — maximum cloud cover percentage accepted</li>
<li><b><code>max_items</code></b> — maximum number of STAC items requested</li>
<li><b><code>full_cover_threshold</code></b> — minimum AOI fraction covered by one tile</li>
<li><b><code>n_anchors</code></b> — number of temporal anchors used in the time selection logic</li>
<li><b><code>window_days</code></b> — temporal window around each anchor</li>
<li><b><code>collection</code></b> — STAC collection identifier</li>
</ul>

<p>
Additional internal scene-catalog parameters still come from code/env defaults:
</p>

<ul>
<li><code>use_tile_selector</code></li>
<li><code>allow_union</code></li>
<li><code>max_union_tiles</code></li>
</ul>

<h3>assets_manifest</h3>

<p>
Controls which selected scenes are kept in the manifest and how downloads are handled.
</p>

<ul>
<li><b><code>max_scenes</code></b> — optional cap on scenes included in the manifest</li>
<li><b><code>upload_to_gcs</code></b> — whether raw assets should later be uploaded</li>
</ul>

<p>
Other important manifest parameters are currently resolved from mode, env, or entrypoint defaults:
</p>

<ul>
<li><code>download_n</code></li>
<li><code>band_resolution</code></li>
<li><code>max_download_workers</code></li>
<li><code>raw_storage_mode</code></li>
</ul>

<h3>timestamps_aggregation</h3>

<p>
Controls how multiple tiles for the same timestamp are merged into one mosaic.
</p>

<ul>
<li><b><code>merge_method</code></b> — merge strategy used by raster merge</li>
<li><b><code>resampling</code></b> — reprojection / warp resampling method</li>
<li><b><code>nodata</code></b> — output nodata value in aggregated rasters</li>
</ul>

<h3>ndvi_composites</h3>

<p>
Controls how aggregated rasters are turned into NDVI composites.
</p>

<ul>
<li><b><code>min_scenes_per_month</code></b> — minimum scenes required for a monthly composite</li>
<li><b><code>fallback_to_quarterly</code></b> — build a quarterly composite if monthly coverage is insufficient</li>
<li><b><code>strategy</code></b> — compositing strategy, currently <code>monthly</code></li>
<li><b><code>max_scenes_per_period</code></b> — optional cap per period</li>
<li><b><code>cloud_masking</code></b> — whether to use SCL masking</li>
<li><b><code>upload_to_gcs</code></b> — upload toggle</li>
</ul>

<hr>

<h2>8. Environment Variable Layer</h2>

<p>
Global runtime defaults are defined in:
</p>

<pre>
thess_geo_analytics.core.settings
</pre>

<p>
This includes:
</p>

<ul>
<li>repo root and data lake paths</li>
<li>default collection</li>
<li>global nodata</li>
<li>default resampling</li>
<li>default raster resolution</li>
<li>scene catalog internal flags</li>
<li>asset storage settings</li>
<li>upload bucket names</li>
<li>credentials</li>
<li>debug / verbose / notebook flags</li>
</ul>

<p>
Important examples:
</p>

<ul>
<li><code>DATA_LAKE</code></li>
<li><code>DEFAULT_COLLECTION</code></li>
<li><code>DEFAULT_RASTER_RESOLUTION</code></li>
<li><code>ASSETS_BAND_RESOLUTION</code></li>
<li><code>THESS_MAX_DOWNLOAD_WORKERS</code></li>
<li><code>THESS_GDAL_NUM_THREADS</code></li>
<li><code>THESS_NDVI_MAX_WORKERS</code></li>
<li><code>THESS_NDVI_DEBUG</code></li>
<li><code>CDSE_USERNAME</code></li>
<li><code>CDSE_PASSWORD</code></li>
</ul>

<p>
This means the project is not purely YAML-driven yet: deployment and infrastructure concerns still live in environment variables.
</p>

<hr>

<h2>9. Why the EntryPoints Expose CLI Parameters</h2>

<p>
The entrypoints are intentionally not fully “locked” to YAML.
They expose the parameters most likely to be changed during day-to-day use.
</p>

<p>
This is useful for:
</p>

<ul>
<li>debugging one stage without editing config files</li>
<li>testing smaller runs</li>
<li>changing worker counts on a given machine</li>
<li>trying a new output path or date window</li>
<li>recomputing one artifact without touching the rest of the pipeline</li>
</ul>

<p>
The entrypoints are therefore designed as <b>thin operational shells</b> around the pipelines.
They translate YAML + env + CLI into a dataclass or parameter object and then call the real processing code.
</p>

<hr>

<h2>10. EntryPoint-by-EntryPoint Parameterization</h2>

<h3>ExtractAoi</h3>

<p>
Very thin entrypoint.
It mostly reads:
</p>

<ul>
<li><code>region_name</code></li>
<li><code>aoi_id</code></li>
</ul>

<p>
Why so few parameters?
Because AOI extraction is intended to be fully config-driven in normal usage.
</p>

<h3>BuildSceneCatalog</h3>

<p>
Exposes many CLI parameters because this is the main external query step.
Typical overrides:
</p>

<ul>
<li>AOI path</li>
<li>date start</li>
<li>cloud threshold</li>
<li>max items</li>
<li>collection</li>
<li>tile selector flags</li>
<li>anchor count</li>
<li>window days</li>
<li>max union tiles</li>
</ul>

<p>
Why parameterized like this?
Because scene search is the stage most likely to need quick iteration.
</p>

<h3>BuildAssetsManifest</h3>

<p>
Exposes operational download parameters:
</p>

<ul>
<li>max scenes</li>
<li>date start</li>
<li>sort mode</li>
<li>download count</li>
<li>download toggle</li>
<li>band resolution</li>
<li>download workers</li>
<li>output table name</li>
<li>raw storage mode</li>
</ul>

<p>
Why parameterized like this?
Because manifest construction sits at the boundary between metadata selection and raw data retrieval.
This is exactly the kind of stage where ops-oriented overrides are useful.
</p>

<h3>BuildAggregatedTimestamps</h3>

<p>
Exposes raster assembly parameters:
</p>

<ul>
<li>max workers</li>
<li>debug</li>
<li>merge method</li>
<li>resampling</li>
<li>nodata</li>
<li>bands</li>
</ul>

<p>
Why parameterized like this?
Because raster aggregation is computationally expensive and often needs quick adjustment for
performance, memory, and debugging.
</p>

<h3>BuildDownsampledAggregatedTimestamps</h3>

<p>
Exposes:
</p>

<ul>
<li>downsample factor</li>
<li>source root</li>
<li>destination root</li>
<li>continuous downsampling method</li>
<li>categorical downsampling method</li>
</ul>

<p>
Why parameterized like this?
Because downsampling is optional and experimental by nature.
It is useful to tweak it quickly without changing the global config.
</p>

<h3>BuildNdviAggregatedComposite</h3>

<p>
The entrypoint mostly reads YAML, but still exposes:
</p>

<ul>
<li>debug</li>
<li>verbose</li>
<li>max workers</li>
</ul>

<p>
Why parameterized like this?
Because the compositing logic is conceptually config-driven, but runtime execution still benefits from worker/debug overrides.
</p>

<h3>BuildNdviMonthlyStatistics</h3>

<p>
Almost no CLI overrides.
This stage is intentionally close to config-driven.
</p>

<p>
Why parameterized like this?
Because this stage is mostly deterministic given the already-produced NDVI composites.
</p>

<h3>BuildNdviClimatology</h3>

<p>
Exposes a minimal switch:
</p>

<ul>
<li><code>--csv-only</code></li>
</ul>

<p>
Why parameterized like this?
Because the only major operational choice here is whether fallback from COGs is allowed when the stats CSV is missing.
</p>

<h3>BuildNdviAnomalyMaps</h3>

<p>
Exposes:
</p>

<ul>
<li>AOI id</li>
<li>COGs directory</li>
<li>year start</li>
<li>year end</li>
<li>recompute climatology</li>
<li>verbose</li>
</ul>

<p>
Why parameterized like this?
Because anomaly computation is often revisited for a selected period or recomputed after climatology adjustments.
</p>

<h3>BuildPixelFeatures</h3>

<p>
Exposes a very small override surface:
</p>

<ul>
<li>output path</li>
</ul>

<p>
The rest is derived from config and repository conventions.
</p>

<p>
Why parameterized like this?
Because pixel feature generation is intended to be the final deterministic stage once anomaly rasters already exist.
</p>

<hr>

<h2>11. Swift Reference: What the Main Parameters Are For</h2>

<h3>Scene retrieval / catalog</h3>

<ul>
<li><b><code>date_start</code></b> — where the temporal analysis starts</li>
<li><b><code>cloud_cover_max</code></b> — strictness of cloud filtering</li>
<li><b><code>max_items</code></b> — how large the catalog request may be</li>
<li><b><code>n_anchors</code></b> — temporal sampling density</li>
<li><b><code>window_days</code></b> — tolerance around anchor dates</li>
<li><b><code>full_cover_threshold</code></b> — how complete a tile must be relative to the AOI</li>
</ul>

<h3>Raw data / asset retrieval</h3>

<ul>
<li><b><code>max_scenes</code></b> — optional cap on retained scenes</li>
<li><b><code>download_n</code></b> — how many scenes are actually downloaded</li>
<li><b><code>band_resolution</code></b> — 10 m or 20 m source bands</li>
<li><b><code>max_download_workers</code></b> — parallel retrieval throughput</li>
</ul>

<h3>Raster assembly</h3>

<ul>
<li><b><code>merge_method</code></b> — how overlapping rasters are merged</li>
<li><b><code>resampling</code></b> — interpolation strategy during alignment</li>
<li><b><code>nodata</code></b> — fill value for invalid pixels</li>
<li><b><code>bands</code></b> — which bands are aggregated</li>
</ul>

<h3>Downsampling</h3>

<ul>
<li><b><code>factor</code></b> — reduction factor relative to source resolution</li>
<li><b><code>continuous_method</code></b> — aggregation for B04/B08</li>
<li><b><code>categorical_method</code></b> — aggregation for SCL</li>
</ul>

<h3>NDVI composites</h3>

<ul>
<li><b><code>strategy</code></b> — monthly or other compositing mode</li>
<li><b><code>min_scenes_per_month</code></b> — minimum data requirement</li>
<li><b><code>fallback_to_quarterly</code></b> — fallback logic when monthly coverage is weak</li>
<li><b><code>max_scenes_per_period</code></b> — optional cap per composite period</li>
<li><b><code>cloud_masking</code></b> — use SCL masking or not</li>
</ul>

<h3>Climatology / anomaly / features</h3>

<ul>
<li><b><code>csv_only</code></b> — force climatology to depend on precomputed stats</li>
<li><b><code>recompute_climatology</code></b> — rebuild climatology from composites even if outputs already exist</li>
<li><b><code>year_start</code> / <code>year_end</code></b> — restrict anomaly years</li>
<li><b><code>out_path</code></b> — place pixel features elsewhere when needed</li>
</ul>

<hr>

<h2>12. Current Limitations</h2>

<ul>
<li>Parameter precedence is not perfectly unified across all entrypoints yet</li>
<li>Some values still live only in code defaults or env variables</li>
<li>The YAML contains a duplicated <code>ndvi_composites</code> block</li>
<li>Some names differ slightly between YAML, dataclasses, and CLI flags</li>
<li>Not all steps are fully driven by one central schema yet</li>
</ul>

<hr>

<h2>13. Practical Summary for the Current Thessaloniki Run</h2>

<p>
For the current run:
</p>

<ul>
<li><b>mode</b> = deep</li>
<li><b>region</b> = Thessaloniki</li>
<li><b>aoi_id</b> = el522</li>
<li><b>date_start</b> = 2023-01-01</li>
<li><b>resolution</b> = 20 m</li>
<li><b>collection</b> = Sentinel-2 L2A</li>
<li><b>cloud threshold</b> = 20%</li>
<li><b>anchor count</b> = 18</li>
<li><b>monthly NDVI strategy</b> with quarterly fallback</li>
<li><b>cloud masking enabled</b></li>
<li><b>aggregation nodata</b> = 0.0</li>
</ul>

<p>
So this is a relatively full, production-like run rather than a lightweight dev/demo setup.
</p>