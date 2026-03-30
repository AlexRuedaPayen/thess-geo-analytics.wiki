<h1>SENTINEL 1</h1>

<h2>INTRODUCTION</h2>

<h3>The Satellite</h3>

<p>
Sentinel 1 is a satellite that captures information by emitting radar waves and measuring how they reflect on the Earth's surface.
</p>

<p>
So it actively sends a signal and measures what comes back (backscatter).
</p>

<ul>
<li>Altitude: ~700 km</li>
<li>Speed: ~7.5 km/s</li>
<li>Orbital period: ~100 minutes (not 1000)</li>
<li>Orbit: near-polar, sun-synchronous</li>
<li>Ascending or descending passes (this will matter later)</li>
</ul>

<p>
Sun-synchronous means it passes over the same place at roughly the same local time.
</p>

<p>
About <strong>10:30 a.m.</strong>:
</p>

<p>
This is mainly important for <strong>Sentinel-2 (optical)</strong>, where:
</p>

<ul>
<li>Good sunlight</li>
<li>Fewer shadows</li>
<li>Stable reflectance</li>
<li>Less cloud formation</li>
</ul>

<p>
For Sentinel-1 this is less important (since radar does not depend on sunlight), but keeping a fixed time helps with consistency.
</p>

<hr>

<h3>Antenna</h3>

<p>
The antenna is where the signal is emitted and received.
Electronics generate an alternating current.
</p>

<p>
I picture the antenna as a dipole where charges move back and forth.
</p>

<ul>
<li>Accelerating charges → electric field</li>
<li>Changing electric field → magnetic field</li>
<li>Together → electromagnetic wave</li>
</ul>

<p>
Formally:
</p>

<p>$$ \nabla \times \mathbf{E} = -\frac{\partial \mathbf{B}}{\partial t} $$</p>
<p>$$ \nabla \times \mathbf{B} = \mu_0 \epsilon_0 \frac{\partial \mathbf{E}}{\partial t} $$</p>

<p>
Which leads to:
</p>

<p>$$ \nabla^2 \mathbf{E} = \mu_0 \epsilon_0 \frac{\partial^2 \mathbf{E}}{\partial t^2} $$</p>

<p>
So waves propagate at:
</p>

<p>$$ c = \frac{1}{\sqrt{\mu_0 \epsilon_0}} $$</p>

<p>
The beam hits Earth and bounces back (backscattering).
</p>

<p>
The antenna then switches to reception mode and measures:
</p>

<ul>
<li>Amplitude</li>
<li>Phase</li>
</ul>

<ul>
<li>VV → same polarization</li>
<li>VH → rotated 90°</li>
</ul>

<hr>

<h3>Aperture</h3>

<p>
The idea is to concentrate the beam to improve resolution.
</p>

<p>
I think of the antenna as a rod where every point emits a signal.
All these signals superimpose.
</p>

<ul>
<li>Phases aligned → constructive</li>
<li>Phase shift → destructive</li>
</ul>

<p>
So the total field is the sum of all contributions:
</p>

<p>$$ E(\theta) \propto \int_{-L/2}^{L/2} e^{i k x \sin\theta} dx $$</p>

<p>
with:
</p>

<ul>
<li>$k = \frac{2\pi}{\lambda}$</li>
<li>$\lambda$ wavelength</li>
</ul>

<p>
Which gives:
</p>

<p>$$ E(\theta) \propto L \cdot \mathrm{sinc}\left(\frac{kL}{2}\sin\theta\right) $$</p>

<p>
Intensity:
</p>

<p>$$ I(\theta) \propto \mathrm{sinc}^2\left(\frac{kL}{2}\sin\theta\right) $$</p>

<p>
So the beam width behaves like:
</p>

<p>$$ \Delta \theta \approx \frac{\lambda}{L} $$</p>

<p>
→ bigger antenna → narrower beam → better resolution
</p>

<hr>

<h3>Trajectory and Periods</h3>

<p>
The satellite sweeps Earth through a band called a <strong>swath</strong>.
</p>

<ul>
<li>Azimuth = direction of motion</li>
<li>Footprint = illuminated region</li>
</ul>

<p>
I separate things into three levels:
</p>

<p><strong>Burst</strong></p>
<p>
A time window where we reconstruct part of the image.
</p>

<p><strong>Pulse</strong></p>
<p>
Each cycle:
</p>
<ul>
<li>emit signal</li>
<li>listen to return</li>
</ul>

<p><strong>Chirp</strong></p>

<p>
Inside each pulse, frequency increases:
</p>

<p>$$ f(t) = f_0 + kt $$</p>

<p>
Phase:
</p>

<p>$$ \phi(t) = 2\pi \left(f_0 t + \frac{k}{2} t^2 \right) $$</p>

<p>
This helps determine how long the signal took to return.
</p>

<p>
To reconstruct a full swath, we stitch bursts together.
</p>

<ul>
<li>Center of bursts → more reliable</li>
<li>Edges → overlap → weighted average</li>
</ul>

<hr>

<h3>Antenna Inclination</h3>

<p>
The antenna is tilted (~20°–45° from nadir).
</p>

<p>
This avoids looking straight down and allows separation of distances.
</p>

<p>
Points at same distance define iso-range curves.
</p>

<hr>

<h3>Signal Analysis</h3>

<p>
All signals come back mixed together from the footprint.
</p>

<p>
So what we receive is a superposition:
</p>

<p>$$ s(t) = \sum_i A_i \, e^{i(2\pi f_{D,i} t + \phi_i)} $$</p>

<p>
Each point contributes:
</p>

<ul>
<li>$A_i$ amplitude</li>
<li>$f_{D,i}$ Doppler</li>
<li>$\phi_i$ phase</li>
</ul>

<p>
Distance comes from delay:
</p>

<p>$$ R = \frac{c \Delta t}{2} $$</p>

<p>
→ gives iso-range curves
</p>

<p>
Motion introduces Doppler:
</p>

<p>$$ f_D = \frac{2v}{\lambda} \sin\theta $$</p>

<p>
→ gives iso-Doppler curves
</p>

<p>
So:
</p>

<p><strong>iso-range ∩ iso-Doppler = position</strong></p>

<p>
Also, by observing the same point multiple times, we simulate a larger antenna:
</p>

<p>$$ L_{\text{synthetic}} \approx vT $$</p>

<p>
→ this improves resolution
</p>

<hr>

<h2>DATA ACQUISITION</h2>

<p>
After each pulse listening phase, data is acquired, buffered, and sent to Earth.
</p>

<pre><code>Sentinel1Packet {
  header {
    timestamp_tx
    timestamp_rx
    pulse_index
    swath_id
    polarization
  }

  data {
    samples[] = [
      (I0, Q0),
      (I1, Q1),
      ...
      (IN, QN)
    ]
  }

  metadata {
    satellite_position
    satellite_velocity
    PRF
    sampling_rate
    radar_frequency
  }
}</code></pre>

<p>
Signal is stored as:
</p>

<p>$$ s(t) = I(t) + iQ(t) $$</p>

<p>
Magnitude:
</p>

<p>$$ |s(t)| = \sqrt{I^2 + Q^2} $$</p>

<p>
Phase:
</p>

<p>$$ \phi = \arctan\left(\frac{Q}{I}\right) $$</p>

<hr>

<h2>Level-1 Analysis</h2>

<ul>
<li>Range compression</li>
<li>Azimuth compression</li>
<li>Geolocation</li>
<li>Radiometric calibration</li>
</ul>