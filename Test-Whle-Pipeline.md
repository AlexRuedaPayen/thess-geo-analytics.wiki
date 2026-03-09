<h1>Whole Pipeline Integration Test</h1>

<p><b>Location:</b></p>

<pre>
tests/auto/integration/test_WholePipelineTest.py
</pre>

<h2>Goal</h2>

<p>
This test runs the full pipeline in an isolated test session while redirecting all outputs to:
</p>

<pre>
tests/artifacts/pipeline_runs/session_single
</pre>

<p>
The folder is overwritten each time the test is run.
</p>

<p>
The purpose of this integration test is to verify that the pipeline still works end-to-end when modifying:
</p>

<ul>
<li>entrypoints</li>
<li>pipelines</li>
<li>builders</li>
<li>geospatial processing modules</li>
</ul>

<p>
It is designed to detect regressions in orchestration and file generation without depending on external APIs or real satellite downloads.
</p>

<p>
This test is intended to run as part of the CI pipeline.
</p>

<hr>

<h2>Testing Strategy</h2>

<p>
The integration test uses:
</p>

<ul>
<li><b>mock services instead of real APIs</b></li>
<li><b>synthetic or decoy raster manipulation instead of real satellite downloads</b></li>
<li><b>basic output validation</b> rather than visual inspection</li>
</ul>

<p>
The objective is not to validate scientific correctness in detail but to ensure that:
</p>

<ul>
<li>each stage runs successfully</li>
<li>expected output files are produced</li>
<li>output tables are non-empty</li>
<li>output rasters have valid dimensions</li>
<li>pipeline path conventions remain stable</li>
</ul>

<p>
This test will also be useful later when refactoring or cleaning the output path schema.
</p>

<hr>

<h2>Step 1 — AOI Extraction</h2>

<h3>Pipeline executed</h3>

<pre>
ExtractAoiPipeline
</pre>

<p>
using:
</p>

<pre>
MockNutsService
</pre>

<h3>Purpose</h3>

<p>
This step verifies that the AOI extraction pipeline can:
</p>

<ul>
<li>call the AOI service layer correctly</li>
<li>generate a valid GeoJSON AOI file</li>
<li>store the result at the expected location</li>
</ul>

<h3>Mock behaviour</h3>

<p>
<code>MockNutsService</code> returns a very simple geometry corresponding to a bounding box over Thessaloniki:
</p>

<pre>
box(22.85, 40.55, 23.05, 40.75)
</pre>

<p>
This geometry is sufficient for testing the pipeline logic without relying on a real administrative boundary service.
</p>

<h3>Validation performed</h3>

<p>
The test verifies that:
</p>

<ul>
<li>the AOI GeoJSON file is created</li>
<li>the output path matches the expected pipeline structure</li>
</ul>

<p>
At this stage the test only checks file existence, not the semantic correctness of the geometry.
</p>

<hr>

<h2>Step 2 — Scene Catalog</h2>

<h3>Pipeline executed</h3>

<pre>
BuildSceneCatalogPipeline
</pre>

<p>
using the <code>aoi_path</code> produced in Step 1 and the mock service:
</p>

<pre>
MockCdseSceneCatalogService
</pre>

<h3>Purpose</h3>

<p>
This step verifies that the scene catalog pipeline can:
</p>

<ul>
<li>query a scene catalog service</li>
<li>build a scene table from returned scene items</li>
<li>filter and organize results</li>
<li>write the expected CSV outputs</li>
</ul>

<h3>Important note</h3>

<p>
This integration test intentionally runs with <b>hardcoded parameters</b> rather than the values defined in
<code>pipeline.thess.yaml</code>.
</p>

<p>
The objective is to verify that the pipeline orchestration does not break, not to test the production configuration.
</p>

<h3>Validation performed</h3>

<p>
The test verifies that the following files are created and non-empty:
</p>

<ul>
<li><code>scenes_catalog.csv</code></li>
<li><code>scenes_selected.csv</code></li>
<li><code>time_serie.csv</code></li>
</ul>

<p>
At this stage the test does <b>not</b> deeply validate the internal logic of <code>TileSelector</code>.
It only verifies that the catalog step executes successfully.
</p>

<hr>

<h2>MockCdseSceneCatalogService</h2>

<h3>Role</h3>

<p>
<code>MockCdseSceneCatalogService</code> is a reusable test double for the real
<code>CdseSceneCatalogService</code>.
</p>

<p>
Its purpose is to simulate a realistic scene catalog service without performing any network calls.
</p>

<h3>High-level behaviour</h3>

<p>
The mock behaves similarly to a real STAC client:
</p>

<ul>
<li><code>search_items()</code> applies:
<ul>
<li>date filtering</li>
<li>cloud cover filtering</li>
<li>maximum item limits</li>
</ul>
</li>

<li><code>items_to_dataframe()</code> converts items into a realistic catalog DataFrame</li>
</ul>

<p>
This allows the rest of the pipeline to behave as if it were interacting with a real satellite provider.
</p>

<hr>

<h2>Offline Scene Generation</h2>

<p>
Synthetic test data is generated from fixtures located in:
</p>

<pre>
tests/fixtures/generators/offline_cdse
</pre>

<p>
This directory contains:
</p>

<ul>
<li><code>aoi.geojson</code></li>
<li><code>data_orbit.yml</code></li>
</ul>

<h3>aoi.geojson</h3>

<p>
Synthetic AOI geometry used as a reference region for tile intersection.
</p>

<h3>data_orbit.yml</h3>

<p>
Defines parameters used to simulate Sentinel-2 satellite passes.
</p>

<p>
These parameters control:
</p>

<ul>
<li>scene revisit behaviour</li>
<li>cloud cover distribution</li>
<li>number of tiles required for full AOI coverage</li>
<li>probability that a pass fully covers the AOI</li>
<li>a spatial buffer around the AOI</li>
</ul>

<p>
Full AOI coverage may require between <b>2 and 11 tiles</b>, which helps test
the robustness of the scene selection logic.
</p>

<p>
Cloud cover is simulated using a:
</p>

<pre>
Beta(2,8)
</pre>

<p>
distribution.
</p>

<hr>

<h2>OfflineTileSetGenerator</h2>

<p>
Synthetic tiles are generated to simulate realistic Sentinel-2 acquisition geometry.
</p>

<h3>General process</h3>

<ol>
<li>
Read the AOI from <code>aoi.geojson</code> and compute its centroid.
</li>

<li>
Generate a grid around the AOI using parameters:
<code>nx</code> and <code>ny</code>.
</li>

<li>
Assign grid indices <code>gi</code> and <code>gj</code> to locate each tile relative to the AOI centroid.
</li>

<li>
Create a base rectangle centered at <code>(0,0)</code> with dimensions:
<code>tile_w</code> and <code>tile_h</code>.
</li>

<li>
Rotate this rectangle by <code>rotate_deg</code> to simulate orbital geometry.
</li>

<li>
Apply deterministic offsets using <code>dx</code> and <code>dy</code>.
</li>

<li>
Apply a small deterministic jitter to avoid an overly regular grid.
</li>

<li>
Translate the tile to:
</li>
</ol>

<pre>
(cx + offx + jx , cy + offy + jy)
</pre>

<p>
where:
</p>

<ul>
<li><code>cx, cy</code> are the AOI centroid coordinates</li>
<li><code>offx, offy</code> are grid offsets</li>
<li><code>jx, jy</code> are jitter offsets</li>
</ul>

<p>
The generated tiles are then checked for intersection with the AOI.
</p>

<hr>

<h2>Tile Output</h2>

<p>
Generated tiles are written to:
</p>

<pre>
tiles.geojson
</pre>

<p>
using a <code>GeoDataFrame</code> with CRS:
</p>

<pre>
EPSG:4326
</pre>

<p>
This CRS is currently repeated in several locations in the codebase and may later
be centralized to avoid duplication.
</p>

<hr>

<h2>Visual Verification</h2>

<p>
Tile overlap can be visually inspected using <b>TileOverlapViewer</b>.
</p>

<p>
In the viewer:
</p>

<ul>
<li>the AOI is displayed with red edges</li>
<li>intersecting tiles appear in orange</li>
</ul>

<p>
This allows manual confirmation that the generated tile footprints intersect the AOI as expected.
</p>

<hr>

<h2>Final Output of the Mock</h2>

<p>
Once tiles are generated, synthetic scenes are created over those tiles using
the parameters defined in <code>data_orbit.yml</code>.
</p>

<p>
These scenes are returned by <code>MockCdseSceneCatalogService</code> as if they were
retrieved from a real STAC catalog.
</p>

<p>
This allows the scene catalog pipeline to exercise:
</p>

<ul>
<li>scene search</li>
<li>filtering</li>
<li>tabular conversion</li>
<li>coverage selection logic</li>
</ul>

<p>
while remaining fully offline.
</p>


Step 3

Step 4

Step 5

Step 6

Step 7

Step 8

Step 9

Step 10