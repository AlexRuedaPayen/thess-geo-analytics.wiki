<hr>

<h3>Constructor</h3>

<p>
<code>aoi_path</code>: where the AOI GeoJSON file is stored
</p>

<ul>

<li>load it as a <code>GeoPandas</code> object</li>

<li>check that it is not empty</li>

<li>dissolve geometries into one single geometry</li>

<li>reproject to its own CRS before doing the union  
(personal observation: this should normally be invariant but avoids potential duplicate geometry issues)</li>

</ul>

<hr>

<h3>build()</h3>

<p>
Returns a structure called <code>AoiWindowResult</code> containing metadata about the raster window corresponding to the AOI.
</p>

<p>
The structure contains:
</p>

<ul>

<li><code>window</code></li>

<li><code>transform</code>  
(the affine transform matching pixels to earth coordinates)</li>

<li><code>crs</code>  
(Coordinate Reference System used)</li>

<li><code>width</code></li>

<li><code>height</code></li>

<li><code>aoi_mask</code>  
(boolean matrix built using <code>rasterize</code> from rasterio where True = inside AOI)</li>

</ul>

<hr>

<h3>Goal</h3>

<p>
Match the AOI to the window / tile currently being processed in the raster.
</p>

<p>
Steps (simplified):
</p>

<ul>

<li>open the reference raster</li>

<li>reproject the AOI to the raster CRS</li>

<li>compute AOI bounds</li>

<li>build a raster window from those bounds</li>

<li>clip the window to the raster extent (avoid out-of-bounds cases)</li>

<li>compute the window transform</li>

<li>rasterize the AOI polygon on the window grid</li>

<li>convert the result to a boolean mask</li>

<li>return all metadata in <code>AoiWindowResult</code></li>

</ul>

<hr>

<h3>Personal observations</h3>

<ul>

<li>the window corresponds to the AOI bounding box in raster space</li>

<li>the exact AOI geometry is restored via the rasterized mask</li>

<li>this allows downstream code to work with a rectangular raster window while still respecting the true AOI shape</li>

</ul>

<hr>