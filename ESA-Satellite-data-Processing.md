<h1>ARD from Ingestion</h1>

<hr>

<h2>Level 1: decoding image</h2>

<h3>Sentinel 1</h3>

<hr>

<h4>Plan</h4>

<p>
RAW SIGNAL $$ s[n,m] $$ 
→ Range compression 
→ Azimuth compression (SAR focusing) 
→ Detection (intensity) 
→ Geometric projection 
→ Level-1 product (SLC or GRD)
</p>

<hr>

<h4>Received signal (telemetry)</h4>

<p>
We receive a signal indexed by two variables:
</p>

<ul>
  <li><b>m</b>: pulse index (equivalent to satellite position along the trajectory)</li>
  <li><b>n</b>: time of reception within a pulse (fast time)</li>
</ul>

<p>
Azimuth corresponds to the direction along the swath (trajectory of the satellite).
</p>

<p>
Each pulse corresponds to:
</p>

<ul>
  <li>a short emission phase</li>
  <li>a reception phase where the signal propagates and comes back</li>
</ul>

<p>
Important intuition:
</p>

<ul>
  <li>Between two pulses, the radar continues receiving echoes from previous emissions</li>
  <li>In an ideal model, pulses would not overlap</li>
  <li>In reality, overlaps exist and are handled mathematically during processing</li>
</ul>

<p>
Each received sample corresponds to a propagation delay:
</p>

<p>$$ R = \frac{c \Delta t}{2} $$</p>

<p>
with $$ c $$ the speed of light.
</p>

<p>
So the raw signal is fundamentally:
</p>

<p>
a mixture of echoes coming from many points at different distances and different positions along the swath.
</p>

<hr>

<h4>Data Processing by ESA</h4>

<h5>Range compression</h5>

<p>
Idea: extract the contribution of signals coming from a fixed distance to the satellite.
</p>

<p>
All points satisfying:
</p>

<p>$$ \|P - S(m)\| = R $$</p>

<p>
form an <b>iso-range curve</b>.
</p>

<p>
Important intuition:
</p>

<p>
At a given pulse position, the radar does not observe a single point but all points located at the same distance.
</p>

<p>
So the received signal at a given delay is:
</p>

<p>
an aggregation of contributions from all points along that iso-range curve.
</p>

<p>
We can think of:
</p>

<p>$$ S[n,m] = \int_{\text{iso-range curve}} \text{signal}(P)\, dP $$</p>

<p>
To isolate this contribution, we correlate the received signal with the emitted chirp:
</p>

<p>
$$ s[n,m] = \int s_{\text{received}}(t)\,\overline{s_{\text{emitted}}(t - n)}\,dt $$
</p>

<p>
Equivalent scalar product:
</p>

<p>
$$ \langle s_{\text{received}}, \overline{s_{\text{emitted}}} \rangle $$
</p>

<p>
Interpretation (key intuition):
</p>

<ul>
  <li>At a fixed frequency (corresponding to a moment in the chirp), signals coming from the correct distance are in phase</li>
  <li>The conjugation aligns phases and reinforces these contributions</li>
  <li>Signals with different frequencies (coming from other delays) are orthogonal and cancel out</li>
</ul>

<p>
Important nuance:
</p>

<ul>
  <li>This operation filters frequency mismatch (incoherence in delay)</li>
  <li>It does NOT remove phase differences between coherent signals</li>
  <li>So geometry information (phase) is preserved</li>
</ul>

<p>
After this step:
</p>

<ul>
  <li>we no longer have a time signal</li>
  <li>we have a complex amplitude associated with a distance</li>
</ul>

<p>
This compresses all azimuth contributions into a distance bin.
</p>

<hr>

<h5>Azimuth compression (SAR focusing)</h5>

<p>
Goal: resolve position along the satellite trajectory.
</p>

<p>
We now exploit the Doppler effect.
</p>

<p>
Doppler frequency is related to relative motion:
</p>

<p>$$ f_D \propto \frac{d}{dt} \|P - S(t)\| $$</p>

<p>
Important intuition:
</p>

<ul>
  <li>The same ground point is observed multiple times as the satellite moves</li>
  <li>Each observation has a slightly different phase and Doppler frequency</li>
  <li>This variation encodes the position of the point along the azimuth direction</li>
</ul>

<p>
We define iso-Doppler curves:
</p>

<p>
points that share the same Doppler frequency.
</p>

<p>
Key geometric idea:
</p>

<ul>
  <li>iso-range gives a distance constraint</li>
  <li>iso-Doppler gives a velocity (azimuth) constraint</li>
  <li>their intersection defines a point</li>
</ul>

<p>
Processing:
</p>

<ul>
  <li>For a fixed range index $$ n $$, we collect signals across pulses $$ m $$</li>
  <li>This forms a signal over slow-time (azimuth)</li>
  <li>We project this signal onto Doppler frequency components (FFT)</li>
</ul>

<p>
Interpretation:
</p>

<ul>
  <li>Each Doppler frequency corresponds to a specific azimuth location</li>
  <li>By aligning phases correctly across pulses, contributions from the same ground point add constructively</li>
  <li>Contributions from other points cancel</li>
</ul>

<p>
This is the core SAR mechanism:
</p>

<p>$$ \sum_i s_i \quad \text{(with phase alignment)} $$</p>

<p>
Synthetic aperture intuition:
</p>

<ul>
  <li>We simulate a very long antenna by combining observations over time</li>
  <li>The longer the synthetic aperture, the finer the azimuth resolution</li>
</ul>

<p>
After this step:
</p>

<ul>
  <li>we obtain a 2D grid (range, azimuth)</li>
  <li>each pixel is still a complex value (amplitude + phase)</li>
</ul>

<hr>

<h5>Detection</h5>

<p>
We convert the complex signal into intensity:
</p>

<p>$$ I = |s|^2 $$</p>

<p>
Important intuition:
</p>

<ul>
  <li>We remove phase information</li>
  <li>We keep only the energy (backscatter strength)</li>
</ul>

<p>
At this stage:
</p>

<ul>
  <li>the signal is no longer a physical electromagnetic field</li>
  <li>it is a relative power measurement</li>
</ul>

<p>
Intensity depends on:
</p>

<ul>
  <li>surface roughness (micro-geometry)</li>
  <li>moisture (affects dielectric properties)</li>
  <li>structure (vegetation, orientation)</li>
</ul>

<hr>

<h5>Geometric projection</h5>

<p>
The image grid is defined in (range, azimuth), not in geographic coordinates.
</p>

<p>
Distances are slanted (not horizontal), and terrain distorts geometry.
</p>

<p>
We solve for point $$ P $$ such that:
</p>

<ul>
  <li>$$ \|P - S(t)\| = R $$ (range equation)</li>
  <li>Doppler equation (azimuth constraint)</li>
  <li>$$ P \in \text{DEM} $$ (terrain constraint)</li>
</ul>

<p>
This is known as Range-Doppler Terrain Correction.
</p>

<p>
We then interpolate the irregular grid into a regular grid (latitude, longitude).
</p>

<p>
Common method: bilinear interpolation.
</p>

<p>
Important intuition:
</p>

<ul>
  <li>we assume local smoothness of the signal</li>
  <li>this assumption can fail at sharp edges</li>
</ul>

<hr>

<h4>Errors of measurement</h4>

<h5>Speckles</h5>

<p>
Each pixel corresponds to an area (~100 m²) containing many scatterers.
</p>

<p>
Each scatterer contributes with a phase:
</p>

<p>$$ \phi = \frac{4\pi}{\lambda} R $$</p>

<p>
With $$ \lambda \approx 5.6 \text{ cm} $$:
</p>

<p>$$ \frac{d\phi}{dR} \approx 224 \text{ rad/m} $$</p>

<p>
So even millimeter-scale variations create large phase shifts.
</p>

<p>
Model:
</p>

<p>$$ s = \sum a_i e^{i\phi_i}, \quad \phi_i \sim \mathcal{U}(0, 2\pi) $$</p>

<p>
By central limit theorem:
</p>

<p>$$ s \sim \mathcal{CN}(0, \sigma^2) $$</p>

<p>
Intensity distribution:
</p>

<p>$$ |s|^2 \sim \sigma^2 \cdot \text{Exp}(1) $$</p>

<p>
Interpretation:
</p>

<ul>
  <li>there is an underlying true value $$ \sigma $$</li>
  <li>noise is multiplicative: $$ I = \sigma \cdot \epsilon $$ with $$ \epsilon \sim \text{Exp}(1) $$</li>
</ul>

<p>
Correction methods:
</p>

<ul>
  <li>temporal averaging (reduce speckle, lose temporal detail)</li>
  <li>spatial filtering (neighbour averaging)</li>
</ul>

<p>
Important:
</p>

<ul>
  <li>Range compression preserves phase</li>
  <li>Azimuth compression preserves phase</li>
  <li>Detection removes phase → speckle remains</li>
</ul>

<hr>

<h5>Geometric distortions</h5>

<p><b>Foreshortening:</b> slopes facing the radar appear compressed (points with different ground distance have similar slant range).</p>

<p><b>Layover:</b> top of objects appears before bottom → mapping is not injective (irreversible).</p>

<p><b>Shadow:</b> radar cannot see behind steep terrain → no solution to $$ \|P - S(t)\| = R $$.</p>

<p>
Some distortions are partially correctable, others are not.
</p>

<hr>

<h5>Radiometric distortion</h5>

<p>
Backscatter depends on incidence angle and distance:
</p>

<p>$$ I \propto \sigma^0 \frac{\cos(\theta)}{R^2} $$</p>

<p>
ESA normalizes to:
</p>

<p>$$ \sigma^0 = I \frac{R^2}{\cos(\theta)} $$</p>

<p>
We obtain reflectivity as if measured:
</p>

<ul>
  <li>at unit distance</li>
  <li>with perpendicular incidence</li>
</ul>

<hr>

<h5>Interpolation errors</h5>

<p>
We assume local smoothness when interpolating.
</p>

<p>
Issues arise at:
</p>

<ul>
  <li>sharp edges</li>
  <li>high gradients</li>
</ul>

<p>
These areas are less reliable.
</p>

<hr>

<h5>Coherence loss</h5>

<p>
Coherence measures phase stability between two observations:
</p>

<p>
$$ \gamma = \frac{E[s_1 \overline{s_2}]}{\sqrt{E[|s_1|^2] E[|s_2|^2]}} $$
</p>

<ul>
  <li>γ = 1 → perfectly coherent</li>
  <li>γ = 0 → random</li>
</ul>

<p>
Interpretation:
</p>

<ul>
  <li>If the scene is unchanged: $$ s_2 \approx s_1 e^{i\phi} $$</li>
  <li>If the scene changes: coherence decreases</li>
</ul>

<p>
Used for:
</p>

<ul>
  <li>deformation measurement</li>
  <li>elevation estimation</li>
  <li>classification</li>
</ul>

<hr>

<h5>Aliasing</h5>

<p>
Occurs when sampling rate is too low relative to satellite motion.
</p>

<p>
Rare in Sentinel systems due to safeguards.
</p>

<hr>

<h5>Resolution vs pixel</h5>

<p>
Resolution is determined by:
</p>

<ul>
  <li>bandwidth (range resolution)</li>
  <li>synthetic aperture length (azimuth resolution)</li>
</ul>

<p>
Pixel size is a sampling choice and must match acquisition constraints.
</p>

<hr>

<h5>Thermal noise</h5>

<p>
Additive electronic noise affecting low-intensity areas.
</p>

<p>
Less significant than speckle.
</p>


<h2>Level 2: Signal Normalization & Feature Extraction</h2>

<hr>

<p>
At this stage, we no longer work with the raw signal or even directly with intensity.
We work with quantities that are comparable across space and time.
</p>

<p>
Important idea:
</p>

<p>
All our measurements are affected by acquisition conditions:
</p>

<ul>
  <li>antenna gain</li>
  <li>transmitted power</li>
  <li>system losses</li>
  <li>electronics response</li>
  <li>processing scaling</li>
</ul>

<p>
So we consider that what we measure is proportional to the true signal:
</p>

<p>
$$ I \propto C \cdot (\text{true backscatter}) $$
</p>

<p>
where $$ C $$ is a calibration constant.
</p>

<p>
We will not detail this part, but it is important to keep in mind that all values are scaled versions of the true signal.
</p>

<hr>

<h3>Sigma naught (σ⁰)</h3>

<p>
The measured intensity depends on:
</p>

<ul>
  <li>distance to the satellite</li>
  <li>angle of observation</li>
  <li>system scaling</li>
</ul>

<p>
So two identical surfaces can produce different measured intensities.
</p>

<p>
Goal:
</p>

<p>
transform measured intensity → intrinsic surface response
</p>

<p>
Intuition:
</p>

<ul>
  <li>If we shine a flashlight on a wall and move away → brightness decreases</li>
  <li>If we tilt the wall → brightness also changes</li>
</ul>

<p>
σ⁰ standardizes the measurement to remove these effects.
</p>

<h4>Distance correction</h4>

<p>
Energy spreads with distance:
</p>

<p>
$$ I \propto \frac{1}{R^2} $$
</p>

<p>
Correction:
</p>

<p>
$$ I \cdot R^2 $$
</p>

<h4>Incidence angle correction</h4>

<p>
If the radar hits at angle $$ \theta $$:
</p>

<ul>
  <li>energy is spread over a larger surface</li>
  <li>less energy per unit area</li>
</ul>

<p>
Correction:
</p>

<p>
$$ \frac{1}{\cos(\theta)} $$
</p>

<h4>Final expression</h4>

<p>
$$ \sigma^0 \propto \frac{I \cdot R^2}{\cos(\theta)} $$
</p>

<p>
Reminder: $$ \theta $$ is typically between 20° and 45°.
</p>

<hr>

<h3>Link with previous signal model</h3>

<p>
From previous section:
</p>

<p>
$$ |s|^2 \sim \sigma \cdot \text{Exp}(1) $$
</p>

<ul>
  <li>$$ \sigma $$ = measured backscatter power</li>
  <li>$$ \sigma^0 $$ = normalized intrinsic backscatter</li>
</ul>

<p>
Important:
</p>

<p>
σ⁰ is still noisy (speckle remains).
</p>

<hr>

<h3>What σ⁰ enables</h3>

<ul>
  <li>compare pixels across the image</li>
  <li>build features (VV, VH, ratios)</li>
  <li>analyze time series</li>
  <li>start interpreting surface physics</li>
</ul>

<hr>

<h3>Gamma naught (γ⁰)</h3>

<p>
σ⁰ assumes flat terrain.
</p>

<p>
But in reality:
</p>

<ul>
  <li>flat ground → energy concentrated</li>
  <li>sloped ground → energy spread</li>
</ul>

<p>
Let local slope be $$ \theta_{local} $$.
</p>

<p>
Then:
</p>

<p>
$$ \gamma^0 \propto \frac{I \cdot R^2}{\cos(\theta_{local})} $$
</p>

<p>
Interpretation:
</p>

<ul>
  <li>Without γ⁰: slopes facing radar appear too bright</li>
  <li>Slopes away appear too dark</li>
  <li>γ⁰ normalizes slope effects</li>
</ul>

<p>
To compute $$ \theta_{local} $$:
</p>

<ul>
  <li>we use a Digital Elevation Model (DEM)</li>
</ul>

<hr>

<h3>Backscatter physics</h3>

<p>
Now:
</p>

<p>
pixel = $$ \gamma^0 $$
</p>

<p>
We interpret it through three main drivers:
</p>

<p>
$$ \gamma^0 = f(\text{roughness}, \text{moisture}, \text{structure}) $$
</p>

---

<h4>Roughness</h4>

<p>
Roughness is relative to wavelength:
</p>

<p>
$$ \lambda \approx 5.6 \text{ cm} $$
</p>

<p>
Important intuition:
</p>

<ul>
  <li>A surface smooth relative to λ reflects energy away (specular reflection)</li>
  <li>A rough surface scatters energy in multiple directions → some returns to radar</li>
</ul>

<p>
Small height variations also induce strong phase variations (as seen earlier).
</p>

<p>
Backscatter is directional, not isotropic.
</p>

---

<h4>Moisture</h4>

<p>
Water increases reflectivity:
</p>

<ul>
  <li>dry soil → weak interaction</li>
  <li>wet soil → strong interaction</li>
</ul>

---

<h4>Structure</h4>

<p>
Describes how 2D or 3D the surface is.
</p>

<ul>
  <li><b>Surface scattering</b>: simple reflection (bare soil, fields)</li>
  <li><b>Volume scattering</b>: multiple internal reflections (vegetation)</li>
</ul>

<p>
In volume scattering, the signal bounces inside the medium → complex return.
</p>

<hr>

<h3>Polarization (VV vs VH)</h3>

<p>
Radar waves have a direction of oscillation.
</p>

<ul>
  <li>VV: same orientation on emission and reception</li>
  <li>VH: rotated polarization</li>
</ul>

<p>
Interpretation:
</p>

<ul>
  <li>Smooth surfaces preserve polarization → strong VV, weak VH</li>
  <li>Complex structures scramble polarization → strong VH</li>
</ul>

<hr>

<h3>Typical surface responses</h3>

<ul>
  <li><b>Water</b>: smooth, specular → very dark</li>
  <li><b>Crops</b>: moderate roughness, volume scattering → temporal variability</li>
  <li><b>Forest</b>: strong volume scattering, depolarization → bright VH</li>
  <li><b>Urban</b>: double-bounce reflections → very bright (especially VV)</li>
</ul>