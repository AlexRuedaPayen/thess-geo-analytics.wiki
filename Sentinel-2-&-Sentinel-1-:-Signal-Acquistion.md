<h1>Sentinel-2 and Sentinel-1: Signal Acquisition</h1>

<hr>

<h2>Plan</h2>
<ul>
  <li>Orbit and acquisition logic</li>
  <li>What is a wave (intuition)</li>
  <li>Sentinel-2 (optical physics)</li>
  <li>Sentinel-1 (radar physics)</li>
  <li>Transmitted data (packets)</li>
</ul>

<hr>

<h2>1. Orbit and acquisition</h2>

<p>
Two satellites, orbiting over the Earth at approximately 700–800 km above ground.
They are non-stationary (not geostationary), making a full Earth orbit in about:
</p>

<p>$$ T \approx 100 \text{ minutes} $$</p>

<p>Speed:</p>

<p>$$ v \approx 7.5 \text{ km/s} $$</p>

<p>
They sweep the Earth with a wide swath, allowing full coverage every 4–5 days at mid-latitudes.
</p>

<h3>Sun-synchronous orbit</h3>

<p>
Sun-synchronous means the satellite always observes a given location at nearly the same local solar time.
</p>

<p>
For Sentinel-2: around 10:30 a.m. (descending pass).
</p>

<ul>
  <li>ascending (south to north)</li>
  <li>descending (north to south)</li>
</ul>

<p>
The key idea is consistent illumination conditions.
</p>

<h3>Why 10:30?</h3>

<ul>
  <li>good sunlight</li>
  <li>fewer shadows</li>
  <li>stable reflectance</li>
  <li>lower cloud formation than afternoon</li>
  <li>avoids pixel saturation</li>
</ul>

<p>
Intuition: always observing fields under similar lighting conditions.
</p>

<h3>Constellation</h3>

<p>
Satellites follow the same orbit but at different positions along it.
</p>

<p>
Intuition: same path, different timing → more frequent observations.
</p>

<hr>

<h2>2. Wave intuition</h2>

<h3>Field</h3>

<p>
A field is a function describing how a quantity behaves at each point in space:
</p>

<p>$$ F(x,y,z,t) $$</p>

<p>
It tells how something would behave if placed at that point.
</p>

<h3>Two waves of interest</h3>

<ul>
  <li>light (wave and particles)</li>
  <li>electromagnetic wave (perturbation of the field)</li>
</ul>

<p>$$ E = h\nu $$</p>
<p>$$ c = \lambda \nu $$</p>

<h3>Wave</h3>

<p>
A wave is a propagating perturbation of a system.
</p>

<p>
A perturbation propagates through space and is not instantaneous:
</p>

<p>$$ c \approx 3 \times 10^8 \text{ m/s} $$</p>

<h3>Oscillation</h3>

<p>
If repeated regularly:
</p>

<p>$$ \psi(x,t) = A \cos(kx - \omega t) $$</p>

<p>
Intuition: predictable oscillation → measurable interaction with matter.
</p>

<hr>

<h2>3. Sentinel-2 physics (optical)</h2>

<h3>Acquisition</h3>

<p>
Scans a line like a code bar:
</p>

<ul>
  <li>pixel: 10 m × 10 m</li>
  <li>line: ~290 km</li>
</ul>

<p>
Records one line at a time while moving forward.
</p>

<h3>Sun emission</h3>

<p>$$ E(\lambda) $$</p>

<p>
Continuous spectrum → white light.
</p>

<h3>Bands</h3>

<p>
13 spectral bands, each corresponding to a wavelength interval:
</p>

<p>$$ L_b = \int_{\lambda_1}^{\lambda_2} L(\lambda)\, d\lambda $$</p>

<p>
Intuition: multiple views of the same field.
</p>

<h3>Measurement</h3>

<p>
Incoming vs reflected light.
</p>

<h3>Intensity</h3>

<p>$$ E = h\nu $$</p>
<p>$$ E \propto N_{\text{photons}} $$</p>

<p>
More photons → stronger signal.
</p>

<h3>Detector</h3>

<ul>
  <li>photons hit silicon</li>
  <li>electrons excited</li>
  <li>charge created</li>
  <li>voltage generated</li>
</ul>

<p>$$ Q = I \cdot t $$</p>

<p>
Light is converted into electricity.
</p>

<h3>Speed constraint</h3>

<p>$$ \Delta t \approx \frac{10}{7500} \approx 1.3 \text{ ms} $$</p>

<p>
Measurements must be very fast to maintain resolution.
</p>

<h3>Metadata</h3>

<ul>
  <li>position</li>
  <li>time</li>
  <li>velocity</li>
</ul>

<hr>

<h2>4. Sentinel-1 physics (radar)</h2>

<h3>Antenna</h3>

<p>
Same antenna alternates between emission and reception.
</p>

<h3>Emission</h3>

<p>
Accelerating electrons creates electromagnetic waves.
</p>

<p>
Pulse = short emission period.
</p>

<p>
Pulses repeat and overlaps are handled mathematically.
</p>

<h3>Interaction</h3>

<p>
Wave reaches surface → charges move → energy re-emitted.
</p>

<h3>Chirp</h3>

<p>$$ s(t) = A \cdot e^{i(2\pi f_0 t + \pi k t^2)} $$</p>

<p>
Frequency varies over time.
</p>

<p>
Higher bandwidth → better time precision.
</p>

<h3>Geometry</h3>

<p>
Beam at ~20–45°:
</p>

<ul>
  <li>avoids mirror reflection</li>
  <li>captures structure</li>
</ul>

<p>$$ I(\theta) $$</p>

<h3>Reception</h3>

<p>$$ s_r(t) = \int A(\tau)\, e^{i\phi(\tau)} d\tau $$</p>

<h3>Signal</h3>

<p>$$ \phi = \frac{4\pi R}{\lambda} $$</p>

<p>$$ s = A e^{i\phi} $$</p>

<p>
Encodes intensity and geometry.
</p>

<h3>Polarization</h3>

<ul>
  <li>VV</li>
  <li>VH</li>
</ul>

<h3>Distance and motion</h3>

<p>$$ R = \frac{c \Delta t}{2} $$</p>
<p>$$ f_D = \frac{2v}{\lambda} $$</p>

<h3>SAR effect</h3>

<p>$$ \sum s_i \rightarrow \text{constructive interference} $$</p>

<p>
Signals align → resolution increases.
</p>

<h3>Synthetic aperture</h3>

<p>
Longer effective antenna → better resolution.
</p>

<hr>

<h2>5. Transmitted data</h2>

<h3>Sentinel-2</h3>

<p>
Packet:
</p>

<p>
header: timestamp, line_index, tile_reference<br>
data: bands (arrays of pixels)<br>
metadata: satellite_position, viewing_geometry, calibration_params
</p>

<p>$$ \rho \propto N_{\text{photons}} $$</p>

<p>
Photon count is a reflectance proxy.
</p>

<h3>Sentinel-1</h3>

<p>
Packet:
</p>

<p>
header: timestamp_tx, timestamp_rx, pulse_index, swath_id, polarization<br>
data: samples (I, Q)<br>
metadata: satellite_position, satellite_velocity, PRF, sampling_rate, radar_frequency
</p>

<p>$$ s = I + iQ $$</p>

<h3>Pulse repetition</h3>

<p>
1000–5000 pulses per second.
</p>

<h3>Sampling</h3>

<p>
Multiple samples per pulse → enables SAR reconstruction.
</p>