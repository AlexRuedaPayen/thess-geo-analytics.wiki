<hr>

<h3>Regex helpers</h3>

<p>
Used to detect the temporal period encoded in raster filenames.
</p>

<ul>

<li>
Detect the <b>year</b> and either:
<ul>
<li>a <b>month</b> (<code>YYYY-MM</code>)</li>
<li>a <b>quarter</b> (<code>YYYY-Q1</code> to <code>YYYY-Q4</code>)</li>
</ul>
</li>

<li>
Three helpers are defined:
<ul>
<li><code>_PERIOD_RE</code> → matches either month or quarter</li>
<li><code>_MONTH_RE</code> → matches monthly periods</li>
<li><code>_QUARTER_RE</code> → matches quarterly periods</li>
</ul>
</li>

</ul>

<hr>

<h3>Parameters</h3>

<ul>

<li>
<code>aoi_id</code>  
→ identifier of the AOI currently processed
</li>

<li>
<code>stats_csv</code>  
→ path to the CSV file storing per-period statistics
</li>

<li>
<code>fill_missing_months_from_quarters</code>  
→ if a monthly value is missing, use the corresponding quarterly NDVI value to fill the gap
</li>

<li>
<code>out_parquet</code>  
→ writes the time series table to  
<code>outputs/tables/nvdi_timeseries.parquet</code>

<ul>
<li>Parquet is a compressed columnar format</li>
<li>supposed to be faster to read for large datasets</li>
<li>in this project the dataset is small, so the benefit is mostly theoretical</li>
</ul>
</li>

<li>
<code>out_fig</code>  
→ output figure showing the NDVI time series
</li>

</ul>

<hr>

<h3>Inputs</h3>

<p>
Input rasters are expected at:
</p>

<pre>
RepoPaths.run_root()/outputs/cogs/ndvi_{period}_{aoi}.tif
</pre>

<p>
Each raster must:
</p>

<ul>

<li>have a valid <code>period</code> name (month or quarter)</li>

<li>use a defined CRS</li>

<li>cover at least ~95% of the AOI</li>

<li>not contain only NoData values</li>

</ul>

<hr>

<h3>Goal</h3>

<p>
Each NDVI raster represents the median NDVI of a given period.
</p>

<p>
For each raster, the pipeline unpacks the NDVI values of all pixels and computes summary statistics:
</p>

<ul>

<li><code>mean_ndvi</code></li>

<li><code>median_ndvi</code></li>

<li><code>p10_ndvi</code>  
(personal note: this should usually be negative — otherwise something may be wrong)</li>

<li><code>p90_ndvi</code></li>

<li><code>valid_pixel_ratio</code>  
→ ratio of valid NDVI pixels (between -1 and 1) compared to NoData values</li>

<li><code>count_valid_pixels</code></li>

<li><code>count_total_pixels</code></li>

<li><code>period</code>  
→ should be either monthly or quarterly (not both simultaneously — may require debugging)</li>

<li><code>tif_path</code>  
→ pointer to the input raster</li>

</ul>

<hr>

<h3>Validation</h3>

<p>
Validation is currently manual and performed using:
</p>

<ul>

<li>the output CSV table</li>

<li>the generated time-series figure</li>

</ul>

<p>
These outputs allow quick inspection of NDVI trends and possible anomalies.
</p>

<hr>

<h3>Functions</h3>

<h4>Step 1 — Period statistics</h4>

<p>
<code>_build_period_stats_for_all_existing(aoi_id, stats_csv)</code>
</p>

<ul>

<li>locate all NDVI composite rasters</li>

<li>verify that filenames follow the expected period naming scheme</li>

<li>build a dataframe containing:
<ul>
<li>period</li>
<li>aoi_id</li>
<li>path to raster</li>
</ul>
</li>

<li>compute statistics for each raster</li>

<li>write the resulting table to CSV</li>

</ul>

<hr>

<p>
<code>_compute_stats_for_tif(tif_path)</code>
</p>

<ul>

<li>open the raster using <code>rasterio</code></li>

<li>read the first band (NDVI)</li>

<li>convert NoData values to <code>NaN</code></li>

<li>extract valid pixel values</li>

<li>compute summary statistics</li>

<li>return them as a dictionary</li>

</ul>

<p>
Personal observation:  
the statistics computation itself is straightforward once valid pixels are isolated.
</p>

<hr>

<h4>Step 2 — Time series construction</h4>

<p>
<code>_build_time_series_from_stats(df_stats, aoi_id, fill_missing)</code>
</p>

<ul>

<li>select rows corresponding to the AOI</li>

<li>separate monthly and quarterly periods</li>

<li>build the final time series using either:
<ul>
<li>monthly values</li>
<li>or quarterly values if monthly data is unavailable</li>
</ul>
</li>

</ul>

<hr>

<p>
<code>_build_quarterly_series(df_q)</code>
</p>

<ul>

<li>convert quarterly periods to timestamps</li>

<li>build a chronological time series</li>

</ul>

<hr>

<p>
<code>_build_monthly_series_with_optional_quarter_fill(df_month, df_q, fill_missing)</code>
</p>

<ul>

<li>convert monthly periods to timestamps</li>

<li>generate a full monthly timeline</li>

<li>merge existing monthly NDVI values</li>

<li>optionally fill missing months using quarterly values</li>

</ul>

<hr>

<h4>Legacy outputs</h4>

<ul>

<li>
<code>nvdi_timeseries.parquet</code>  
→ legacy output name kept for compatibility with earlier pipeline versions.
</li>

<li>
<code>ndvi_timeseries.parquet</code>  
→ canonical output name used going forward.
</li>

</ul>

<p>
Both files contain the same data; the legacy file avoids breaking downstream scripts that may still expect the old naming.
</p>

<hr>

<h4>Plotting</h4>

<p>
<code>_plot_time_series(df_ts, out_path)</code>
</p>

<ul>

<li>generate a simple NDVI time-series plot</li>

<li>display mean and median NDVI curves</li>

<li>save the figure as a PNG file</li>

</ul>

<hr>

 