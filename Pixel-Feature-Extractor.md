<hr>

<h3>Parameters</h3>

<ul>

<li>
<code>nodata = -9999</code>  
→ NoData value used in the anomaly rasters
</li>

<li>
<code>anomaly_threshold</code>  
→ threshold used to define whether an anomaly is considered significant
</li>

<li>
<code>years_for_recovery</code>  
→ parameter used for the recovery-related feature
</li>

</ul>

<hr>

<h3>Goal</h3>

<p>
Compute 7 different features from the NDVI anomaly time series in order to compress the time direction into one multi-band raster.
</p>

<p>
The idea is to concatenate the temporal signal into a smaller feature space for future machine learning work at pixel level:
</p>

<ul>

<li>unsupervised classification</li>

<li>self-supervised or auto-supervised approaches</li>

<li>change detection / vegetation behaviour analysis</li>

</ul>

<p>
The function returns a NumPy array representing raster pixels with shape:
</p>

<pre>
(height, width, dim)
</pre>

<p>
where <code>dim = 7</code>.
</p>

<hr>

<h3>Input</h3>

<p>
The input <code>stack</code> is a NumPy array representing the anomaly score through time for each pixel.
</p>

<p>
Shape:
</p>

<pre>
(T, H, W)
</pre>

<ul>

<li><code>T</code> = time dimension</li>
<li><code>H</code> = tile / raster height</li>
<li><code>W</code> = tile / raster width</li>

</ul>

<p>
The anomaly score is computed relative to the monthly or quarterly NDVI climatology.
</p>

<p>
First preprocessing step:
</p>

<ul>

<li>force all values to <code>float32</code></li>

<li>convert NoData to <code>np.nan</code></li>

<li>so:
<pre>-9999 → np.nan</pre>
</li>

</ul>

<p>
After this, <code>nd</code> is a proper tensor of shape:
</p>

<pre>
(T, H, W)
</pre>

<hr>

<h3>Feature 1 — Trend slope</h3>

<p>
Goal:
estimate whether anomaly values tend to increase or decrease through time for each pixel.
</p>

<p>
Formula used:
</p>

<pre>
cov(nd, ts) / var(ts)
</pre>

<p>
where <code>ts</code> is the time axis.
</p>

<p>
Implementation note:
</p>

<ul>

<li><code>t = np.arange(T, dtype=np.float32)</code></li>

<li><code>t[:, None, None]</code> is used to project the 1D time axis into a broadcastable tensor of shape <code>(T, 1, 1)</code></li>

<li>this allows vectorized computation over the full spatial tile</li>

</ul>

<p>
Interpretation:
</p>

<ul>

<li>positive slope → anomalies tend to increase over time</li>

<li>negative slope → anomalies tend to decrease over time</li>

<li>near-zero slope → relatively stable anomaly behaviour</li>

</ul>

<p>
Careful:
</p>

<p>
This is currently not fully correct, because the code assumes evenly spaced time steps:
</p>

<pre>
t = np.arange(T, dtype=np.float32)
</pre>

<p>
But in practice we do not necessarily have every month.
The data can be patchy.
So this is an oversimplification and should later be replaced by a version using the real timestamps.
</p>

<hr>

<h3>Feature 2 — Seasonal standard deviation</h3>

<p>
Goal:
measure how much the anomaly varies seasonally for each pixel.
</p>

<ul>

<li>extract the month from every timestamp  
(personal note: it would be safer to put a <code>try/except</code> here)</li>

<li>group values by month</li>

<li>compute the mean anomaly for each month</li>

<li>then compute the standard deviation across these monthly means</li>

</ul>

<p>
Uses:
</p>

<ul>

<li><code>np.nanmean</code>  
→ ignores NaNs unless everything is NaN</li>

</ul>

<p>
Interpretation:
</p>

<ul>

<li>high value → strong seasonal anomaly variability</li>

<li>low value → more stable anomaly pattern across seasons</li>

</ul>

<hr>

<h3>Feature 3 — Minimum anomaly</h3>

<p>
Goal:
capture the worst anomaly reached by each pixel over time.
</p>

<ul>

<li>take the minimum anomaly across all timestamps</li>

<li>use <code>np.nanmin</code>  
→ ignore NaNs unless everything is NaN</li>

</ul>

<p>
Interpretation:
</p>

<ul>

<li>very negative minimum anomaly → vegetation probably reached a very unhealthy state at some point</li>

</ul>

<hr>

<h3>Feature 4 — Recovery ratio</h3>

<p>
Goal:
estimate whether a pixel recovered after a strong anomaly event.
</p>

<p>
This is meant to capture the ratio between the post-disturbance state and the disturbed state.
</p>

<p>
Personal note:
this feature needs to be described more precisely in the code / docs, because right now the intuition is clear but the exact implementation rule should be made more explicit.
</p>

<hr>

<h3>Feature 5 — Anomaly persistence</h3>

<p>
Goal:
measure how long a negative or positive anomaly persists through time.
</p>

<p>
This should help distinguish:
</p>

<ul>

<li>brief shocks</li>

<li>persistent degradation</li>

<li>persistent abnormal improvement / recovery</li>

</ul>

<p>
Personal note:
same as above, the intuition is useful, but the exact formal definition should be made more explicit in the documentation.
</p>

<hr>

<h3>Feature 6 — NDVI variance</h3>

<p>
Goal:
measure the overall temporal variability of the anomaly signal for each pixel.
</p>

<p>
Interpretation:
</p>

<ul>

<li>high variance → unstable anomaly behaviour through time</li>

<li>low variance → more stable temporal behaviour</li>

</ul>

<hr>

<h3>Feature 7 — NDVI skew</h3>

<p>
Goal:
measure the asymmetry of the anomaly distribution through time.
</p>

<p>
Interpretation:
</p>

<ul>

<li>negative skew → stronger or more frequent negative anomaly tails</li>

<li>positive skew → stronger or more frequent positive anomaly tails</li>

</ul>

<p>
This can help distinguish different vegetation behaviours even when variance is similar.
</p>

<hr>

<h3>Personal remarks / limitations</h3>

<ul>

<li>the trend slope is currently the most obvious oversimplification because it assumes regular temporal spacing</li>

<li>this is not really true if the time series is incomplete or irregular</li>

<li>month extraction for seasonal statistics should probably be protected by a <code>try/except</code></li>

<li>features 4 and 5 still deserve a cleaner mathematical definition in the documentation</li>

<li>overall the logic is good, but some parts are still closer to a prototype than a finalized feature engineering module</li>

</ul>

<hr>

<h3>Summary</h3>

<p>
This feature extractor takes a NDVI anomaly tensor of shape:
</p>

<pre>
(T, H, W)
</pre>

<p>
and converts it into a feature tensor of shape:
</p>

<pre>
(H, W, 7)
</pre>

<p>
So the transformation is:
</p>

<pre>
anomaly time series per pixel
    → 7 temporal summary features per pixel
    → feature raster ready for later ML work
</pre>

<hr>