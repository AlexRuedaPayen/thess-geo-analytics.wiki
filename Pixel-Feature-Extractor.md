<hr>

<h3>Parameters</h3>

<ul>

<li>
<code>nodata = -9999</code><br>
→ NoData value used in the anomaly rasters
</li>

<li>
<code>anomaly_threshold</code><br>
→ threshold used to define whether an anomaly is considered significant
</li>

<li>
<code>years_for_recovery</code><br>
→ parameter used for the recovery-related feature
</li>

</ul>

<hr>

<h3>Goal</h3>

<p>
Compute 7 different features from the NDVI anomaly time series in order to compress the time direction into a single multi-band raster.
</p>

<p>
The idea is to convert the temporal signal into a smaller feature space for future machine learning work at pixel level:
</p>

<ul>

<li>unsupervised classification</li>
<li>self-supervised / auto-supervised approaches</li>
<li>change detection or vegetation behaviour analysis</li>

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

<li><code>T</code> → time dimension</li>
<li><code>H</code> → tile / raster height</li>
<li><code>W</code> → tile / raster width</li>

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

</ul>

<pre>
-9999 → np.nan
</pre>

<p>
After this transformation, <code>nd</code> becomes a tensor of shape:
</p>

<pre>
(T, H, W)
</pre>

<hr>

<h3>Feature 1 — Trend slope</h3>

<p>
Goal: estimate whether anomaly values tend to increase or decrease through time for each pixel.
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
Implementation notes:
</p>

<ul>

<li>
<code>t = np.arange(T, dtype=np.float32)</code>
</li>

<li>
<code>t[:, None, None]</code> projects the 1D time axis into a broadcastable tensor of shape <code>(T, 1, 1)</code>
</li>

<li>
this allows vectorized computation over the full spatial tile
</li>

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
<b>Important limitation:</b>
</p>

<p>
This is currently not fully correct because the code assumes evenly spaced time steps:
</p>

<pre>
t = np.arange(T, dtype=np.float32)
</pre>

<p>
In practice we do not necessarily have every month.  
The data can be patchy, so this is an oversimplification and should eventually be replaced by a version using real timestamps.
</p>

<hr>

<h3>Feature 2 — Seasonal standard deviation</h3>

<p>
Goal: measure how much the anomaly varies seasonally for each pixel.
</p>

<ul>

<li>extract the month from each timestamp (personal note: a <code>try/except</code> would probably be safer)</li>
<li>group values by month</li>
<li>compute the mean anomaly for each month</li>
<li>compute the standard deviation across these monthly means</li>

</ul>

<p>
Uses:
</p>

<ul>

<li><code>np.nanmean</code> → ignores NaNs unless everything is NaN</li>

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
Goal: capture the worst anomaly reached by each pixel over time.
</p>

<ul>

<li>take the minimum anomaly across all timestamps</li>
<li>use <code>np.nanmin</code> (ignores NaNs unless everything is NaN)</li>

</ul>

<p>
Interpretation:
</p>

<ul>

<li>very negative minimum anomaly → vegetation likely reached a very unhealthy state at some point</li>

</ul>

<hr>

<h3>Feature 4 — Recovery ratio</h3>

<p>
Goal: estimate whether a pixel recovered after a strong anomaly event.
</p>

<p>
The idea is to compare the early part of the time series with the most recent observations.
</p>

<p>
Personal note: the intuition is clear but the implementation still deserves a cleaner formal description.
</p>

<p>
Current logic:
</p>

<ul>

<li>if fewer than 4 observations → return <code>np.nan</code></li>

<li>otherwise:</li>

<ul>

<li>compute total period length (in days)</li>
<li>estimate observation frequency</li>
<li>compute number of observations corresponding to the recovery window (<code>years_for_recovery</code>)</li>
<li>define two windows (early and recent observations)</li>
<li>compute the ratio between the two means</li>

</ul>

</ul>

<p>
Note: irregular time series again make this somewhat fragile.
</p>

<hr>

<h3>Feature 5 — Anomaly persistence</h3>

<p>
Goal: measure how long a negative or positive anomaly persists through time.
</p>

<p>
This helps distinguish:
</p>

<ul>

<li>brief shocks</li>
<li>persistent degradation</li>
<li>persistent abnormal improvement / recovery</li>

</ul>

<hr>

<h3>Feature 6 — NDVI variance</h3>

<p>
Goal: measure the overall temporal variability of the anomaly signal.
</p>

<p>
Interpretation:
</p>

<ul>

<li>high variance → unstable anomaly behaviour</li>
<li>low variance → more stable behaviour</li>

</ul>

<hr>

<h3>Feature 7 — NDVI skew</h3>

<p>
Goal: measure asymmetry of the anomaly distribution through time.
</p>

<p>
Interpretation:
</p>

<ul>

<li>negative skew → stronger or more frequent negative anomaly tails</li>
<li>positive skew → stronger or more frequent positive anomaly tails</li>

</ul>

<p>
This can help distinguish vegetation behaviours even when variance is similar.
</p>

<hr>

<h3>Personal remarks / limitations</h3>

<ul>

<li>trend slope assumes regular time spacing, which is often false for real satellite data</li>
<li>time irregularity affects several features (especially recovery)</li>
<li>month extraction for seasonal statistics should be protected by <code>try/except</code></li>
<li>features 4 and 5 still deserve clearer mathematical definitions</li>
<li>overall logic is sound but parts of the implementation remain closer to a prototype than a finalized feature engineering module</li>

</ul>

<hr>

<h3>Summary</h3>

<p>
This feature extractor transforms a NDVI anomaly tensor:
</p>

<pre>
(T, H, W)
</pre>

<p>
into a feature tensor:
</p>

<pre>
(H, W, 7)
</pre>

<p>
So the transformation is:
</p>

<pre>
NDVI anomaly time series (per pixel)
    → 7 temporal summary features
    → feature raster usable for machine learning
</pre>

<hr>