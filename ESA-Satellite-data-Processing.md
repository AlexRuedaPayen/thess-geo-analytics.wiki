<h3>Level 1: decoding image</h3>

<h4>Sentinel-1</h4>

<p>
Level-1 processing for Sentinel-1 can be seen as four main steps:
</p>

<p>
Raw signal \( s[n,m] \)<br>
→ Range compression<br>
→ Azimuth compression (SAR focusing)<br>
→ Detection (intensity)<br>
→ Geometric projection<br>
→ Level-1 product (SLC or GRD)
</p>

<hr>

<h5>Signal indexing</h5>

<p>
We first describe the raw received signal with two indices:
</p>

<p>
$$
s[n,m]
$$
</p>

<ul>
  <li><strong>m</strong>: pulse index, which is also the satellite position along its trajectory at the moment of emission</li>
  <li><strong>n</strong>: reception-time index within that pulse</li>
</ul>

<p>
So:
</p>

<ul>
  <li><strong>m</strong> moves along the swath, following the satellite trajectory</li>
  <li><strong>n</strong> samples what is received after emission</li>
</ul>

<p>
Azimuth here is the direction along the swath, that is, along the satellite trajectory.  
In practice, we can think of it as one line among the family of lines parallel to the swath and intersecting the illuminated footprint.
</p>

<p>
Intuition:
each received value \( s[n,m] \) is not yet a pixel. It is just one measurement taken for one pulse and one reception time.
</p>

<hr>

<h5>1. Range compression</h5>

<p>
Idea:
extract the value of the aggregated signal coming from points at equal distance from the satellite for a given pulse.
</p>

<p>
We call this an <strong>iso-range curve</strong>.
</p>

<p>
Its equation is:
</p>

<p>
$$
\|P - S(m)\| = R
$$
</p>

<ul>
  <li><strong>P</strong>: point on the ground</li>
  <li><strong>S(m)</strong>: satellite position at pulse \(m\)</li>
  <li><strong>R</strong>: distance from satellite to ground point</li>
</ul>

<p>
So for one pulse \(m\), all ground points at the same distance form one iso-range curve.
</p>

<p>
The received signal for that range bin can be viewed as an aggregation over that curve:
</p>

<p>
$$
s[n,m] = \int_{x \in \text{iso-range curve}} \sigma(x)\,dx
$$
</p>

<p>
The goal of range compression is to isolate the contribution corresponding to one emitted chirp delay.
</p>

<p>
To do that, we compare the received signal with the emitted one by matched filtering.
</p>

<p>
Using an inner product:
</p>

<p>
$$
\langle s_{\mathrm{received}}, \overline{s_{\mathrm{emitted}}} \rangle
$$
</p>

<p>
The bar denotes the complex conjugate.
</p>

<p>
Equivalent integral form:
</p>

<p>
$$
\int s_{\mathrm{received}}(t)\,\overline{s_{\mathrm{emitted}}(t)}\,dt
$$
</p>

<p>
Intuition:
for a fixed frequency component of the chirp, the received signal is:
</p>

<ul>
  <li>either aligned with the emitted signal, so it adds constructively</li>
  <li>or not aligned, so it compensates or cancels</li>
</ul>

<p>
So after this operation we no longer have a signal evolving in time in the same way.  
We now have a compressed amplitude associated with one distance bin.
</p>

<p>
Later, energy will come from:
</p>

<p>
$$
|s|^2
$$
</p>

<p>
Range compression therefore means:
compressing all azimuth contributions into one distance coordinate.
</p>

<hr>

<h5>2. Azimuth compression (SAR focusing)</h5>

<p>
After range compression, we know the distance coordinate, but not yet the exact position along azimuth.
</p>

<p>
We now use Doppler information.
</p>

<p>
Doppler frequency is linked to the variation of the distance between satellite and target over time.
</p>

<p>
We define the <strong>iso-Doppler curve</strong> as the set of points with the same Doppler frequency.
</p>

<p>
A simplified relation is:
</p>

<p>
$$
f_D \propto \frac{d}{dt}\|P - S(t)\|
$$
</p>

<p>
where:
</p>

<ul>
  <li><strong>P</strong>: ground point</li>
  <li><strong>S(t)</strong>: satellite position as a function of time</li>
  <li><strong>f_D</strong>: Doppler frequency</li>
</ul>

<p>
Intuition:
the same iso-range curve contains many possible ground points.  
To separate them, we use how the signal frequency changes because the satellite is moving.
</p>

<p>
So:
</p>

<ul>
  <li>range gives one curve</li>
  <li>Doppler gives another curve</li>
  <li>their intersection identifies the target location</li>
</ul>

<p>
To do that, we sum signals across pulses \(m\), at fixed range position, and decompose them into Doppler frequencies.
</p>

<p>
This is why FFT is used:
it projects the azimuth signal onto the Doppler-frequency basis.
</p>

<p>
In simplified form:
</p>

<p>
$$
s[n] = \sum_m s[n,m]
$$
</p>

<p>
and then this azimuth signal is analyzed in frequency.
</p>

<p>
Intuition:
each Doppler frequency corresponds to one azimuth location.
</p>

<p>
At the end of azimuth compression, we obtain a grid over the illuminated area.
But at this stage, a pixel is still a complex signal, not yet just a brightness value.
</p>

<hr>

<h5>3. Detection (convert to intensity)</h5>

<p>
After focusing, we remove phase and keep energy.
</p>

<p>
We compute the norm of the complex signal:
</p>

<p>
$$
|s| = \sqrt{I^2 + Q^2}
$$
</p>

<p>
or equivalently the intensity:
</p>

<p>
$$
|s|^2
$$
</p>

<p>
Brightness here corresponds to the strength of the backscatter.
</p>

<p>
At this point, the signal is no longer in the original field unit form.  
After correlation and compression, what we keep is effectively an amplitude, then a power-like quantity.
</p>

<p>
The intensity depends on:
</p>

<ul>
  <li>surface roughness</li>
  <li>moisture</li>
  <li>structure</li>
</ul>

<p>
Intuition:
</p>

<ul>
  <li>if the surface is rough at the scale of the wavelength, more energy returns</li>
  <li>if it is smooth, energy is more easily deflected away</li>
  <li>water changes the interaction strongly, both in energy and sometimes in field orientation</li>
</ul>

<hr>

<h5>4. Geometric projection</h5>

<p>
At this stage we have energy values on a grid defined in:
</p>

<ul>
  <li>range</li>
  <li>azimuth</li>
</ul>

<p>
But this grid is not yet a regular Earth map.
</p>

<p>
Distances are not horizontal, because acquisition is side-looking and terrain introduces distortions.
</p>

<p>
So we project the data onto the Earth surface.
</p>

<p>
This uses:
</p>

<ul>
  <li>satellite position</li>
  <li>timing</li>
  <li>a Digital Elevation Model (DEM)</li>
</ul>

<p>
We map:
</p>

<p>
$$
(\text{range}, \text{azimuth}) \rightarrow (\text{latitude}, \text{longitude}, \text{elevation})
$$
</p>

<p>
The ground point \(P\) is obtained as the solution of three constraints:
</p>

<ul>
  <li>range equation</li>
  <li>Doppler equation</li>
  <li>terrain constraint</li>
</ul>

<p>
Terrain constraint:
</p>

<p>
$$
P \in \text{DEM surface}
$$
</p>

<p>
This is the basis of Range-Doppler Terrain Correction.
</p>

<p>
After that, we turn the irregular grid into a regular grid by interpolation.
</p>

<p>
A common method is bilinear interpolation.
</p>

<p>
Intuition:
once distance, azimuth, satellite position, and terrain elevation are matched, we still need to resample values onto a regular Earth-referenced raster.
</p>

<hr>

<h5>Result</h5>

<p>
At the end of these steps, we obtain a Level-1 product:
</p>

<ul>
  <li><strong>SLC</strong> if we keep the focused complex signal</li>
  <li><strong>GRD</strong> if we keep detected and projected intensity values</li>
</ul>

<p>
So the logic is:
</p>

<ul>
  <li>raw received signal</li>
  <li>compress in range</li>
  <li>compress in azimuth</li>
  <li>convert to intensity if needed</li>
  <li>project onto Earth coordinates</li>
</ul>