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
At this stage, we move from raw intensity to quantities that are comparable across space and time.
</p>

<p>
All measurements are affected by acquisition conditions:
</p>

<ul>
  <li>antenna gain</li>
  <li>transmitted power</li>
  <li>system losses</li>
  <li>electronics response</li>
  <li>processing scaling</li>
</ul>

<p>
So we consider:
</p>

<p>$$ I \propto C \cdot (\text{true backscatter}) $$</p>

<p>
with $$ C $$ a calibration constant (we do not detail it further).
</p>

<hr>

<h3>Sigma naught (σ⁰)</h3>

<p>
Measured intensity depends on:
</p>

<ul>
  <li>distance to satellite</li>
  <li>incidence angle</li>
  <li>system scaling</li>
</ul>

<p>
So two identical surfaces can produce different values.
</p>

<p>
Goal:
</p>

<p>
measured intensity → intrinsic surface response
</p>

<p>
Intuition:
</p>

<ul>
  <li>moving away from a source reduces intensity</li>
  <li>tilting a surface spreads energy</li>
</ul>

<h4>Corrections</h4>

<p>
Distance:
</p>

<p>$$ I \propto \frac{1}{R^2} \quad \Rightarrow \quad I \cdot R^2 $$</p>

<p>
Incidence angle:
</p>

<p>$$ \frac{1}{\cos(\theta)} $$</p>

<p>
Final:
</p>

<p>$$ \sigma^0 \propto \frac{I \cdot R^2}{\cos(\theta)} $$</p>

<p>
Reminder: $$ \theta \approx 20^\circ - 45^\circ $$
</p>

<hr>

<h3>Link with previous signal</h3>

<p>$$ |s|^2 \sim \sigma \cdot \text{Exp}(1) $$</p>

<ul>
  <li>$$ \sigma $$ = measured backscatter</li>
  <li>$$ \sigma^0 $$ = normalized surface response</li>
</ul>

<p>
σ⁰ remains noisy (speckle still present).
</p>

<hr>

<h3>Gamma naught (γ⁰)</h3>

<p>
σ⁰ assumes flat terrain.
</p>

<p>
But:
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

<p>$$ \gamma^0 \propto \frac{I \cdot R^2}{\cos(\theta_{local})} $$</p>

<p>
Interpretation:
</p>

<ul>
  <li>Without γ⁰: slope facing radar too bright</li>
  <li>Slope away → too dark</li>
  <li>γ⁰ normalizes terrain slope</li>
</ul>

<p>
To compute $$ \theta_{local} $$:
</p>

<ul>
  <li>use DEM → surface normal estimation</li>
</ul>

<hr>

<h3>Backscatter physics</h3>

<p>
We now interpret:
</p>

<p>pixel = $$ \gamma^0 $$</p>

<p>
Through:
</p>

<p>$$ \gamma^0 = f(\text{roughness}, \text{moisture}, \text{structure}) $$</p>

---

<h4>Roughness</h4>

<p>
Roughness is relative to wavelength:
</p>

<p>$$ \lambda \approx 5.6 \text{ cm} $$</p>

<p>
Intuition:
</p>

<ul>
  <li>Smooth surface → specular reflection → energy deflected away</li>
  <li>Rough surface → scattering in all directions → some energy returns</li>
</ul>

<p>
Small height variations produce large phase variations (as seen earlier).
</p>

<p>
Backscatter is directional (not isotropic).
</p>

---

<h4>Moisture</h4>

<ul>
  <li>Dry soil → weak interaction</li>
  <li>Wet soil → strong reflection</li>
</ul>

---

<h4>Structure</h4>

<p>
Nature of surface:
</p>

<ul>
  <li><b>Surface scattering</b>: simple reflection (soil, fields)</li>
  <li><b>Volume scattering</b>: multiple internal reflections (vegetation)</li>
</ul>

<p>
Signal bounces inside → complex return.
</p>

<hr>

<h3>Polarization (VV vs VH)</h3>

<p>
Radar wave has an oscillation direction.
</p>

<ul>
  <li>VV: same orientation</li>
  <li>VH: rotated</li>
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
  <li><b>Crops</b>: moderate roughness, volume scattering → temporal variation</li>
  <li><b>Forest</b>: strong volume scattering → bright VH</li>
  <li><b>Urban</b>: double-bounce → very bright (especially VV)</li>
</ul>

<hr>

<h3>Feature engineering</h3>

<p>
We work with:
</p>

<p>pixel = $$ \gamma^0 $$</p>

<p>
Goal: separate physical causes.
</p>

---

<h4>Raw channels</h4>

<ul>
  <li>VV → surface + structure</li>
  <li>VH → volume / complexity</li>
</ul>

---

<h4>Ratios</h4>

<p>$$ \frac{VV}{VH} $$</p>

<p>
Removes:
</p>

<ul>
  <li>global intensity scale</li>
  <li>part of geometry effects</li>
</ul>

<p>
Highlights structure.
</p>

<ul>
  <li>high VV/VH → smooth / urban</li>
  <li>low VV/VH → vegetation</li>
</ul>

---

<h4>Log transform</h4>

<p>$$ \gamma^0_{dB} = 10 \log_{10}(\gamma^0) $$</p>

<ul>
  <li>better scaling</li>
  <li>multiplicative speckle becomes additive</li>
  <li>differences easier to interpret than ratios</li>
</ul>

---

<h4>Temporal features</h4>

<ul>
  <li>mean → reduce speckle</li>
  <li>difference → detect change (flood, deforestation, moisture)</li>
  <li>variance → dynamic vs stable areas</li>
</ul>

---

<h3>Typical patterns</h3>

<ul>
  <li><b>Vegetation</b>: VH high, VV/VH low, temporal variation high</li>
  <li><b>Water</b>: VV low, VH low, stable</li>
  <li><b>Urban</b>: VV high, VV/VH high, stable</li>
</ul>

<hr>

<h3>Time series & stability</h3>

<p>
A single image is hard to interpret.
</p>

<p>
Interpretation relies on temporal comparison.
</p>

---

<h4>Temporal signatures</h4>

<ul>
  <li>Crops → periodic changes</li>
  <li>Water → consistently low</li>
  <li>Urban → stable, high</li>
</ul>

---

<h4>Coherence</h4>

<p>$$ \gamma = \frac{E[s_1 \overline{s_2}]}{\sqrt{E[|s_1|^2] E[|s_2|^2]}} $$</p>

<p>
Measures phase stability.
</p>

<ul>
  <li>used for deformation</li>
  <li>change detection</li>
  <li>quality masking</li>
</ul>

<hr>

<h3>Masking</h3>

<p>
We mask unreliable pixels (set to NoData).
</p>

<p>
Main masks:
</p>

<ul>
  <li><b>Shadow mask</b>: terrain blocking signal</li>
  <li><b>Layover mask</b>: geometry corruption</li>
  <li><b>Noise floor</b>: low signal → thermal noise dominates</li>
  <li><b>Coherence mask</b>: low stability</li>
</ul>

<p>
Condition example:
</p>

<p>$$ \gamma^0 < \text{threshold} $$</p>

---

<h3>DEM sources</h3>

<ul>
  <li>SRTM (30m)</li>
  <li>Copernicus DEM (10m / 30m)</li>
  <li>ASTER GDEM</li>
</ul>

<p>
DEM is used to compute:
</p>

<ul>
  <li>surface normals</li>
  <li>local slope</li>
  <li>geometric corrections</li>
</ul>