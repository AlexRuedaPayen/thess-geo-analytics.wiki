<hr>

<h3>Goal</h3>

<p>
For a scene, use the <code>SCL</code> band (Scene Classification Layer) to produce a mask
for pixels corresponding to:
</p>

<ul>
<li>cloud shadows</li>
<li>cloud medium probability</li>
<li>cloud high probability</li>
<li>thin cirrus</li>
</ul>

<p>
Note: these classes are produced by ESA as part of the Sentinel-2 processing pipeline
to evaluate noisy or unreliable pixels in the imagery.
</p>

<hr>

<h3>Constructor</h3>

<p>
Takes a <code>CloudMaskConfig</code> structure as input.
</p>

<p>
The default configuration masks the following SCL classes:
</p>

<ul>
<li><code>3</code> → cloud shadows</li>
<li><code>8</code> → cloud medium probability</li>
<li><code>9</code> → cloud high probability</li>
<li><code>10</code> → thin cirrus</li>
</ul>

<p>
Personal note: cirrus are weird clouds — I enjoyed learning about them.
</p>

<hr>

<h3><code>build_invalid_mask_from_scl(scl, scl_nodata)</code></h3>

<p><b>Goal</b></p>

<p>
Return a NumPy array identifying pixels that should be masked.
</p>

<p>
The returned array is a boolean mask where:
</p>

<ul>
<li><code>True</code> → pixel should be masked</li>
<li><code>False</code> → pixel is valid</li>
</ul>

<p>
Pixels are marked invalid if:
</p>

<ul>
<li>their SCL class belongs to the masked classes</li>
<li>or they correspond to the SCL nodata value</li>
</ul>

<hr>

<h3><code>read_scl_as_target_grid(scl_path, target_profile)</code></h3>

<p><b>Goal</b></p>

<p>
Read the SCL raster and reproject / resample it to match the target raster grid.
</p>

<p>
Steps (simplified):
</p>

<ul>

<li>open the SCL raster</li>

<li>create a destination array matching the target raster dimensions</li>

<li>reproject the SCL raster into the target grid</li>

<li>use nearest-neighbour resampling (since SCL is categorical data)</li>

<li>return:
<ul>
<li>SCL values on the target grid</li>
<li>the SCL nodata value</li>
</ul>
</li>

</ul>

<hr>

<h3>Criticism / observations</h3>

<ul>

<li>The impact of each SCL class has not been thoroughly studied yet.</li>

<li>The current configuration is mostly a default choice.</li>

<li>Future iterations might:
<ul>
<li>expand the masked classes</li>
<li>or relax some of them (for example thin cirrus)</li>
</ul>
</li>

<li>Nearest-neighbor resampling is used here because the SCL layer is categorical.</li>

<li>This choice is conservative for now.</li>

</ul>

<hr>