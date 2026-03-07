<hr>

<h3>Goal</h3>

<p>
Abstraction of NDVI operations.
</p>

<p>
The goal is to take two raster inputs and:
</p>

<ul>
<li>check that they are correctly aligned</li>
<li>compute NDVI from them</li>
<li>prepare the output raster metadata</li>
<li>apply masks and convert invalid values to a writable NoData value</li>
</ul>

<hr>

<h3>Constructor</h3>

<p>
Takes a configuration structure as input.
</p>

<p>
The current configuration mainly defines how NoData should be treated:
</p>

<ul>
<li>NoData is converted to <code>-9999.0</code></li>
<li>This is outside the normal NDVI range (<code>-1</code> to <code>1</code>)</li>
<li>So it is a safe output value for invalid pixels</li>
</ul>

<hr>

<h3><code>_check_alignment(prof_a, prof_b)</code></h3>

<p><b>Goal</b></p>

<p>
Compare key raster profile fields to check that two rasters are compatible.
</p>

<p>
The checked fields are:
</p>

<ul>
<li><code>crs</code></li>
<li><code>transform</code></li>
<li><code>width</code></li>
<li><code>height</code></li>
</ul>

<p>
If one of these differs, raise an error.
</p>

<p>
Reason:
we need both rasters to describe the same pixels on the same grid.
If this is not the case, reprojection is needed.
In this pipeline, reprojection is supposed to have already been handled upstream.
</p>

<hr>

<h3><code>compute_ndvi(red, nir)</code></h3>

<p><b>Goal</b></p>

<p>
Compute NDVI from the two input bands for a given raster window.
</p>

<ul>

<li>Convert both arrays to <code>np.float32</code>  
(personal note: this is the safe choice)</li>

<li>Compute:
<code>(NIR - RED) / (NIR + RED)</code></li>

<li>If both bands are zero for a pixel:
<ul>
<li>there is no reflectance information</li>
<li>so the result is set to <code>np.nan</code></li>
</ul>
</li>

<li>The expected NDVI range is <code>-1</code> to <code>1</code></li>

<li>Values are clipped to that interval  
(personal note: this avoids small numerical drift)</li>

<li>Interpretation remains the usual one:
<ul>
<li>low NDVI → poor vegetation health</li>
<li>high NDVI → healthier vegetation</li>
</ul>
</li>

</ul>

<hr>

<h3><code>read_bands(b04_path, b08_path)</code></h3>

<p><b>Goal</b></p>

<p>
Read the two input bands and prepare the output raster profile.
</p>

<ul>

<li>Open both rasters with <code>rasterio</code></li>

<li>Read and copy their raster profiles</li>

<li>Check alignment between the two profiles  
(this should normally already be guaranteed by previous pipeline steps, but it is still a good safety check)</li>

<li>Read band 1 from both rasters into NumPy arrays</li>

<li>Create the output raster profile by copying the red band profile</li>

<li>Update the output profile so that:
<ul>
<li>data type is <code>float32</code></li>
<li>band count is <code>1</code></li>
<li>NoData is the value defined in the configuration structure</li>
</ul>
</li>

</ul>

<p>
Returns:
</p>

<ul>
<li><code>red</code></li>
<li><code>nir</code></li>
<li><code>out_profile</code></li>
</ul>

<hr>

<h3><code>apply_mask_to_ndvi(ndvi, invalid_mask)</code></h3>

<p><b>Goal</b></p>

<p>
Apply an invalid mask to the NDVI array.
</p>

<ul>

<li>Turn invalid pixels (for example cloudy pixels) into <code>np.nan</code></li>

<li>Do this on a copy of the array  
(personal observation: Python references can be counterintuitive here, so copying is safer)</li>

</ul>

<hr>

<h3><code>to_nodata(ndvi_masked)</code></h3>

<p><b>Goal</b></p>

<p>
Convert <code>np.nan</code> values to the configured NoData value.
</p>

<ul>

<li>Replace all <code>np.nan</code> values with the NoData value defined in the configuration</li>

<li>This is important because GeoTIFF writing expects an explicit NoData value</li>

<li><code>np.nan</code> alone would not be enough for correct raster output handling</li>

<li>Return the result as <code>float32</code></li>

</ul>

<hr>

<h3>Personal observations</h3>

<ul>

<li>This class is basically the NDVI utility layer of the pipeline</li>

<li>It isolates the core NDVI logic from the rest of the workflow</li>

<li>The alignment check is mostly defensive programming:
the rasters should already be aligned at this stage, but checking remains useful</li>

<li>The separation between:
<ul>
<li>compute NDVI</li>
<li>mask invalid pixels</li>
<li>convert to writable NoData</li>
</ul>
keeps the logic cleaner</li>

<li>The NoData convention <code>-9999.0</code> is practical because it is clearly outside normal NDVI values</li>

</ul>

<hr>