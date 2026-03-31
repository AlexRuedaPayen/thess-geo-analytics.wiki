<h1>An explanation on Sentinel 1</h1>

<h2>Plan</h2>

<ul>
  <li>
    <strong>Introduction</strong>
    <ul>
      <li>The satellite</li>
      <li>The antenna</li>
      <li>Aperture and beam formation</li>
      <li>Trajectory, swath, footprint, bursts, pulses, chirps</li>
      <li>Antenna inclination and side-looking geometry</li>
      <li>Signal analysis: iso-range, iso-Doppler, synthetic aperture</li>
      <li>Data acquisition and complex signal representation</li>
    </ul>
  </li>

  <li>
    <strong>Level 1: from burst packets to image</strong>
    <ul>
      <li>Raw telemetry and 2D signal organization</li>
      <li>Range compression</li>
      <li>Azimuth compression</li>
      <li>Synthetic aperture and its link with azimuth compression</li>
      <li>Resolution: range and azimuth</li>
      <li>Detection: conversion to intensity</li>
      <li>Geometric projection and terrain correction</li>
      <li>How the Level-1 product is stored (SAFE, measurement, annotation, metadata)</li>
    </ul>
  </li>

  <li>
    <strong>Measurement errors and distortions</strong>
    <ul>
      <li>Speckle</li>
      <li>Geometric distortions: foreshortening, layover, shadow</li>
      <li>Radiometric distortions</li>
      <li>Resolution versus pixel size</li>
      <li>Interpolation errors</li>
      <li>Coherence loss</li>
      <li>Aliasing</li>
      <li>Thermal noise</li>
    </ul>
  </li>

  <li>
    <strong>Level 1 calibration and normalization</strong>
    <ul>
      <li>Calibration constant</li>
      <li>Sigma naught (σ<sup>0</sup>)</li>
      <li>Gamma naught (γ<sup>0</sup>)</li>
    </ul>
  </li>

  <li>
    <strong>Level 2: interpretation of the backscatter</strong>
    <ul>
      <li>Backscatter physics</li>
      <li>Roughness</li>
      <li>Moisture</li>
      <li>Structure: surface, volume, double-bounce scattering</li>
      <li>Polarization: VV and VH</li>
      <li>Typical signatures: water, crops, forest, urban</li>
    </ul>
  </li>

  <li>
    <strong>Feature engineering and temporal analysis</strong>
    <ul>
      <li>Raw channels: VV and VH</li>
      <li>Ratios: VV/VH</li>
      <li>Log transform in dB</li>
      <li>Temporal mean, delta, and variance</li>
      <li>Time series and temporal signatures</li>
      <li>Coherence as a stability indicator</li>
    </ul>
  </li>

  <li>
    <strong>Masking and auxiliary data</strong>
    <ul>
      <li>Shadow mask</li>
      <li>Layover mask</li>
      <li>Noise-floor mask</li>
      <li>Coherence or quality mask</li>
      <li>Incidence-angle mask</li>
      <li>DEM sources: SRTM, Copernicus DEM, ASTER GDEM</li>
    </ul>
  </li>

  <li>
    <strong>Conclusion</strong>
    <ul>
      <li>From radar signal to interpretable Earth observation data</li>
      <li>Main limitations and precautions</li>
      <li>Possible extensions: InSAR, change detection, classification</li>
    </ul>
  </li>
</ul>

<h2>Introduction</h2>

<h3>The Satellite</h3>

<p>
Sentinel-1 is a <strong>Synthetic Aperture Radar (SAR)</strong> satellite, meaning it actively emits microwave signals and measures the backscattered return.
</p>

<p>
So it is an <strong>active</strong> sensor: it does not wait for sunlight, it sends its own electromagnetic wave and records the backscattered return.
</p>

<ul>
  <li>Altitude: about 700 km</li>
  <li>Speed: about 7.5 km/s</li>
  <li>Orbital period: about 100 minutes</li>
  <li>Orbit: near-polar, sun-synchronous</li>
  <li>Passes: ascending or descending, which matters later for geometry</li>
</ul>

<p>
A sun-synchronous orbit means that the satellite passes over a given region at roughly the same local solar time each cycle.
</p>

<p>
About <strong>10:30 a.m.</strong>: this is mainly a useful convention for <strong>Sentinel-2</strong>, which is optical. In that context, a fixed morning local time gives:
</p>

<ul>
  <li>good sunlight,</li>
  <li>fewer shadows,</li>
  <li>more stable reflectance,</li>
  <li>and often less cloud formation than later in the day.</li>
</ul>

<p>
For <strong>Sentinel-1</strong>, sunlight is not the issue because radar works day and night. Still, a fixed local time helps keep the acquisition geometry and comparison conditions consistent.
</p>

<hr>

<h3>Antenna</h3>

<p>
The antenna is where the radar signal is emitted and received.
Electronics generate an alternating current, and I can think of the antenna as a place where charges oscillate back and forth.
</p>

<p>
That oscillation is what creates the electromagnetic wave:
</p>

<ul>
  <li>accelerating charges create an electric field,</li>
  <li>a changing electric field is coupled to a magnetic field,</li>
  <li>and together they propagate as a wave.</li>
</ul>

<p>
Formally, the two Maxwell equations that matter most here are:
</p>

<p>$$
\nabla \times \mathbf{E} = -\frac{\partial \mathbf{B}}{\partial t}
$$</p>

<p>$$
\nabla \times \mathbf{B} = \mu_0 \epsilon_0 \frac{\partial \mathbf{E}}{\partial t}
$$</p>

<p>
Here:
</p>

<ul>
  <li><strong>E</strong> = electric field vector,</li>
  <li><strong>B</strong> = magnetic field vector,</li>
  <li><strong>∇ ×</strong> = curl operator,</li>
  <li><strong>t</strong> = time,</li>
  <li><strong>μ<sub>0</sub></strong> = vacuum permeability,</li>
  <li><strong>ε<sub>0</sub></strong> = vacuum permittivity.</li>
</ul>

<p>
If I take the curl of the first equation and substitute the second one, I get a wave equation. In vacuum:
</p>

<p>$$
\nabla^2 \mathbf{E} = \mu_0 \epsilon_0 \frac{\partial^2 \mathbf{E}}{\partial t^2}
$$</p>

<p>
Here:
</p>

<ul>
  <li><strong>∇²</strong> = Laplacian operator,</li>
  <li><strong>∂²E / ∂t²</strong> = second derivative with respect to time.</li>
</ul>

<p>
and similarly for <strong>B</strong>. This is the usual wave equation, so the propagation speed is:
</p>

<p>$$
c = \frac{1}{\sqrt{\mu_0 \epsilon_0}}
$$</p>

<p>
Here:
</p>

<ul>
  <li><strong>c</strong> = propagation speed of the electromagnetic wave in vacuum.</li>
</ul>

<p>
The emitted wave reaches the ground, interacts with surfaces, and part of it comes back. That returned part is the <strong>backscatter</strong>.
</p>

<p>
The antenna then switches to reception mode and measures a complex signal, which means it keeps track of:
</p>

<ul>
  <li>the <strong>amplitude</strong>, which tells how strong the return is,</li>
  <li>the <strong>phase</strong>, which tells where the oscillation is in its cycle.</li>
</ul>

<p>
Polarization matters too:
</p>

<ul>
  <li><strong>VV</strong>: transmitted vertically, received vertically,</li>
  <li><strong>VH</strong>: transmitted vertically, received horizontally.</li>
</ul>

<hr>

<h3>Aperture</h3>

<p>
The idea of the antenna aperture is that I do not want the energy to spread in all directions equally. I want a beam that is concentrated enough to get good resolution.
</p>

<p>
I picture the antenna as a rod of finite length <strong>L</strong>. Every point along that rod emits a wave, and all these waves superimpose.
</p>

<ul>
  <li>If phases line up, I get constructive interference.</li>
  <li>If phases are shifted, I get destructive interference.</li>
</ul>

<p>
If I look at a far-field point seen under angle <strong>θ</strong>, the phase contributed by a point located at coordinate <strong>x</strong> along the antenna is shifted by:
</p>

<p>$$
k x \sin\theta
$$</p>

<p>
where
</p>

<p>$$
k = \frac{2\pi}{\lambda}
$$</p>

<p>
Here:
</p>

<ul>
  <li><strong>k</strong> = wave number,</li>
  <li><strong>x</strong> = coordinate along the antenna,</li>
  <li><strong>θ</strong> = observation angle relative to the antenna boresight,</li>
  <li><strong>λ</strong> = wavelength.</li>
</ul>

<p>
So the total field is proportional to:
</p>

<p>$$
E(\theta) \propto \int_{-L/2}^{L/2} e^{i k x \sin\theta}\,dx
$$</p>

<p>
Here:
</p>

<ul>
  <li><strong>E(θ)</strong> = far-field complex electric field in direction θ,</li>
  <li><strong>L</strong> = antenna length,</li>
  <li><strong>i</strong> = imaginary unit, with i² = -1.</li>
</ul>

<p>
This integral can be computed explicitly:
</p>

<p>$$
E(\theta) \propto \left[\frac{e^{i k x \sin\theta}}{i k \sin\theta}\right]_{-L/2}^{L/2}
$$</p>

<p>$$
E(\theta) \propto \frac{e^{i \frac{kL}{2}\sin\theta} - e^{-i \frac{kL}{2}\sin\theta}}{i k \sin\theta}
$$</p>

<p>
Using \( e^{ia} - e^{-ia} = 2i\sin a \), this becomes:
</p>

<p>$$
E(\theta) \propto \frac{2 \sin\left(\frac{kL}{2}\sin\theta\right)}{k\sin\theta}
$$</p>

<p>
and therefore:
</p>

<p>$$
E(\theta) \propto L \,\mathrm{sinc}\!\left(\frac{kL}{2}\sin\theta\right)
$$</p>

<p>
with
</p>

<p>$$
\mathrm{sinc}(u)=\frac{\sin u}{u}
$$</p>

<p>
Here:
</p>

<ul>
  <li><strong>u</strong> = dimensionless variable used inside the sinc function.</li>
</ul>

<p>
The intensity is proportional to the squared magnitude of the field:
</p>

<p>$$
I(\theta) \propto |E(\theta)|^2 \propto \mathrm{sinc}^2\!\left(\frac{kL}{2}\sin\theta\right)
$$</p>

<p>
Here:
</p>

<ul>
  <li><strong>I(θ)</strong> = radiated intensity in direction θ,</li>
  <li><strong>|E(θ)|²</strong> = squared modulus of the complex field.</li>
</ul>

<p>
The first zero of the sinc occurs when:
</p>

<p>$$
\frac{kL}{2}\sin\theta = \pi
$$</p>

<p>
so
</p>

<p>$$
\sin\theta \approx \frac{\lambda}{L}
$$</p>

<p>
For small angles, \( \sin\theta \approx \theta \), so the beam width behaves like:
</p>

<p>$$
\Delta \theta \approx \frac{\lambda}{L}
$$</p>

<p>
Here:
</p>

<ul>
  <li><strong>Δθ</strong> = angular width of the main lobe.</li>
</ul>

<p>
So the main idea is simple:
</p>

<ul>
  <li>bigger antenna <strong>L</strong>,</li>
  <li>smaller angular spread <strong>Δθ</strong>,</li>
  <li>better spatial resolution.</li>
</ul>

<hr>

<h3>Trajectory and Periods</h3>

<p>
As the satellite moves, it illuminates a band on the ground called a <strong>swath</strong>.
</p>

<ul>
  <li><strong>Azimuth</strong> is the direction of motion of the satellite.</li>
  <li><strong>Footprint</strong> is the illuminated region on the ground at a given instant.</li>
</ul>

<p>
I find it useful to separate the acquisition in three nested time scales.
</p>

<p><strong>Burst</strong></p>
<p>
A burst is a time window over which part of the image is reconstructed.
</p>

<p><strong>Pulse</strong></p>
<p>
Each pulse is one emission-reception cycle:
</p>

<ul>
  <li>the radar emits a waveform,</li>
  <li>then it listens to the echoes.</li>
</ul>

<p><strong>Chirp</strong></p>
<p>
The waveform inside one pulse is usually a chirp, meaning its instantaneous frequency changes with time:
</p>

<p>$$
f(t) = f_0 + kt
$$</p>

<p>
Here:
</p>

<ul>
  <li><strong>f(t)</strong> = instantaneous frequency at time t,</li>
  <li><strong>f<sub>0</sub></strong> = starting frequency,</li>
  <li><strong>k</strong> = chirp rate in Hz/s,</li>
  <li><strong>t</strong> = time within the pulse.</li>
</ul>

<p>
The phase is the integral of the angular frequency:
</p>

<p>$$
\phi(t) = 2\pi \int_0^t f(\tau)\,d\tau
$$</p>

<p>$$
\phi(t) = 2\pi \left(f_0 t + \frac{k}{2}t^2\right)
$$</p>

<p>
Here:
</p>

<ul>
  <li><strong>φ(t)</strong> = phase of the chirp,</li>
  <li><strong>τ</strong> = integration variable in time.</li>
</ul>

<p>
So a simple complex form of the transmitted chirp is:
</p>

<p>$$
s_{\text{tx}}(t)=e^{i2\pi\left(f_0 t+\frac{k}{2}t^2\right)}
$$</p>

<p>
Here:
</p>

<ul>
  <li><strong>s<sub>tx</sub>(t)</strong> = transmitted complex signal.</li>
</ul>

<p>
This is important because delay in time can then be estimated very precisely by matched filtering.
</p>

<p>
To reconstruct a full swath, bursts are stitched together. In practice:
</p>

<ul>
  <li>the center of a burst is usually more reliable,</li>
  <li>overlap between burst edges can be combined with weighting.</li>
</ul>

<hr>

<h3>Antenna Inclination</h3>

<p>
The antenna is not pointed straight down. It is tilted sideways, roughly in the range 20° to 45° from nadir.
</p>

<p>
That is important because if the radar looked straight down, range separation would be much less informative geometrically. With side-looking geometry, points at equal distance define meaningful <strong>iso-range curves</strong>.
</p>

<hr>

<h3>Signal Analysis</h3>

<p>
At reception, all echoes coming from the illuminated footprint are mixed together. The signal I receive is therefore a superposition of many elementary returns.
</p>

<p>
A convenient model is:
</p>

<p>$$
s(t)=\sum_i A_i e^{i(2\pi f_{D,i} t + \phi_i)}
$$</p>

<p>
where:
</p>

<ul>
  <li><strong>s(t)</strong> = received complex signal,</li>
  <li><strong>A<sub>i</sub></strong> = amplitude contributed by scatterer i,</li>
  <li><strong>f<sub>D,i</sub></strong> = Doppler frequency of scatterer i,</li>
  <li><strong>φ<sub>i</sub></strong> = phase of scatterer i,</li>
  <li><strong>t</strong> = time.</li>
</ul>

<p>
The first localization cue is the time delay. If a return takes time <strong>Δt</strong> to come back, the corresponding distance is:
</p>

<p>$$
R=\frac{c\Delta t}{2}
$$</p>

<p>
Here:
</p>

<ul>
  <li><strong>R</strong> = slant range distance,</li>
  <li><strong>c</strong> = speed of light,</li>
  <li><strong>Δt</strong> = round-trip travel time.</li>
</ul>

<p>
The factor 2 is there because the wave travels from the satellite to the ground and then back.
</p>

<p>
So fixed delay means fixed distance: that defines an <strong>iso-range curve</strong>.
</p>

<p>
The second cue is Doppler. If the satellite moves at speed <strong>v</strong>, the relative motion shifts the frequency. A simplified expression is:
</p>

<p>$$
f_D=\frac{2v}{\lambda}\sin\theta
$$</p>

<p>
Here:
</p>

<ul>
  <li><strong>f<sub>D</sub></strong> = Doppler frequency,</li>
  <li><strong>v</strong> = relative velocity along the observation geometry,</li>
  <li><strong>λ</strong> = wavelength,</li>
  <li><strong>θ</strong> = observation angle.</li>
</ul>

<p>
So different azimuth positions correspond to different Doppler signatures. That defines <strong>iso-Doppler curves</strong>.
</p>

<p>
Conceptually, the position of a scatterer is recovered by combining both constraints:
</p>

<p><strong>iso-range ∩ iso-Doppler = location</strong></p>

<p>
There is also the synthetic aperture idea: by observing the same point over several pulses, the satellite behaves as if it had a much longer effective antenna.
</p>

<p>$$
L_{\text{synthetic}} \approx vT
$$</p>

<p>
Here:
</p>

<ul>
  <li><strong>L<sub>synthetic</sub></strong> = synthetic aperture length,</li>
  <li><strong>T</strong> = coherent observation time.</li>
</ul>

<hr>

<h2>Level 0 : Signal Acqusition </h2>

<p>
After each pulse listening phase, data is sampled, packetized, buffered, and transmitted to Earth.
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
The received signal is represented as a complex number:
</p>

<p>$$
s(t)=I(t)+iQ(t)
$$</p>

<p>
Here:
</p>

<ul>
  <li><strong>s(t)</strong> = complex received signal,</li>
  <li><strong>I(t)</strong> = in-phase component,</li>
  <li><strong>Q(t)</strong> = quadrature component,</li>
  <li><strong>i</strong> = imaginary unit, with i² = -1.</li>
</ul>

<p>
The magnitude is:
</p>

<p>$$
|s(t)|=\sqrt{I(t)^2+Q(t)^2}
$$</p>

<p>
and the phase is:
</p>

<p>$$
\phi(t)=\arctan\!\left(\frac{Q(t)}{I(t)}\right)
$$</p>

<p>
So the complex representation is really useful because it keeps both strength and phase.
</p>

<hr>

<h2>Level 1 : Make burst packets into an image</h2>

<p>
Once data arrives on Earth, I stop thinking in packets and reorganize everything as a 2D complex signal:
</p>

<p>$$
s[n,m]
$$</p>

<ul>
  <li><strong>n</strong> = pulse index, also called <strong>slow time</strong>, along azimuth,</li>
  <li><strong>m</strong> = sample index inside one received echo, also called <strong>fast time</strong>, related to range.</li>
</ul>

<p>
At this stage, each value still contains mixed contributions from many points on the ground.
</p>

<hr>

<h3>Range compression</h3>

<p>
The first task is to separate signals by distance. I think of this as organizing the signal according to iso-range.
</p>

<p>
For a given satellite position <strong>S(t)</strong>, an iso-range set is:
</p>

<p>$$
\|P-S(t)\| = R
$$</p>

<p>
where:
</p>

<ul>
  <li><strong>P</strong> = point on Earth,</li>
  <li><strong>S(t)</strong> = satellite position at time t,</li>
  <li><strong>R</strong> = distance from the satellite to that point,</li>
  <li><strong>||\cdot||</strong> = Euclidean norm.</li>
</ul>

<p>
Each target at distance <strong>R<sub>i</sub></strong> creates a delayed return with delay:
</p>

<p>$$
\tau_i=\frac{2R_i}{c}
$$</p>

<p>
Here:
</p>

<ul>
  <li><strong>τ<sub>i</sub></strong> = round-trip delay of target i,</li>
  <li><strong>R<sub>i</sub></strong> = distance to target i.</li>
</ul>

<p>
So if the transmitted chirp is <strong>s<sub>tx</sub>(t)</strong>, a simple received model is:
</p>

<p>$$
s_r(t)=\sum_i A_i\, s_{\text{tx}}(t-\tau_i)
$$</p>

<p>
Here:
</p>

<ul>
  <li><strong>s<sub>r</sub>(t)</strong> = received signal before range compression.</li>
</ul>

<p>
Range compression is then done by correlation with a reference chirp. Mathematically:
</p>

<p>$$
s_{\text{rc}}(t)=\int s_r(\tau)\,\overline{s_{\text{tx}}(\tau-t)}\,d\tau
$$</p>

<p>
Here:
</p>

<ul>
  <li><strong>s<sub>rc</sub>(t)</strong> = range-compressed signal,</li>
  <li><strong>τ</strong> = integration variable,</li>
  <li><strong>\overline{s<sub>tx</sub>(\tau-t)}</strong> = complex conjugate of the reference chirp shifted by t.</li>
</ul>

<p>
I am writing the <strong>complex conjugate</strong> with a bar above the function:
</p>

<p>$$
\overline{s_{\text{tx}}(\tau-t)}
$$</p>

<p>
That bar means:
</p>

<ul>
  <li>if <strong>z = a + ib</strong>, then <strong>\(\overline{z} = a - ib\)</strong>,</li>
  <li>so the sign of the imaginary part is reversed.</li>
</ul>

<p>
Why does the conjugate appear? Because in complex correlation and matched filtering, it is what makes equal phases line up correctly instead of rotating away from each other.
</p>

<p>
For example:
</p>

<p>$$
e^{i\phi}\,\overline{e^{i\psi}} = e^{i\phi}e^{-i\psi} = e^{i(\phi-\psi)}
$$</p>

<p>
So the correlation depends on the <strong>phase difference</strong>. When <strong>φ = ψ</strong>, I get:
</p>

<p>$$
e^{i(\phi-\psi)}=1
$$</p>

<p>
which is exactly perfect phase alignment.
</p>

<p>
That is why the matched filter peaks at the right delay:
</p>

<ul>
  <li>if <strong>t = τ<sub>i</sub> = 2R<sub>i</sub>/c</strong>, phases align and the integral adds coherently,</li>
  <li>if <strong>t ≠ τ<sub>i</sub></strong>, phases oscillate and the integral mostly cancels.</li>
</ul>

<p>
So:
</p>

<p>$$
s_{\text{rc}}\!\left(\frac{2R_i}{c}\right)
$$</p>

<p>
is large, while away from that delay the value is much smaller.
</p>

<p>
After range compression:
</p>

<ul>
  <li>each fast-time index <strong>m</strong> corresponds to a <strong>range bin</strong>,</li>
  <li>the signal is focused by distance,</li>
  <li>but it is still complex, because phase is still needed for azimuth focusing.</li>
</ul>

<hr>

<h3>Azimuth compression</h3>

<p>
Now I keep a fixed range bin <strong>m</strong> and I look at the sequence:
</p>

<p>$$
n \mapsto s[n,m]
$$</p>

<p>
This is a signal as a function of pulse number, so along slow time.
</p>

<p>
The same point is observed over several pulses, and its phase evolves because the satellite moves. That phase evolution is what produces the Doppler signature.
</p>

<p>
A simplified Doppler law is:
</p>

<p>$$
f_D=\frac{2v}{\lambda}\sin\theta
$$</p>

<p>
If I now sample pulse after pulse with repetition interval <strong>T<sub>PRF</sub></strong>, a single target contributes approximately:
</p>

<p>$$
s[n,m]\approx A\,e^{i2\pi f_D n T_{\text{PRF}}}
$$</p>

<p>
Here:
</p>

<ul>
  <li><strong>T<sub>PRF</sub></strong> = time between pulses, often equal to 1/PRF,</li>
  <li><strong>PRF</strong> = pulse repetition frequency.</li>
</ul>

<p>
If several targets contribute to the same range bin, then:
</p>

<p>$$
s[n,m]=\sum_i A_i e^{i2\pi f_{D,i} n T_{\text{PRF}}}
$$</p>

<p>
So for fixed <strong>m</strong>, I have a sum of complex exponentials. That is exactly the kind of object Fourier analysis is built for.
</p>

<p>
The family
</p>

<p>$$
\left\{e^{i2\pi f n T_{\text{PRF}}}\right\}
$$</p>

<p>
acts as a basis of oscillating modes indexed by Doppler frequency.
</p>

<p>
The azimuth spectrum is then:
</p>

<p>$$
S(f,m)=\sum_n s[n,m]\,e^{-i2\pi f n T_{\text{PRF}}}
$$</p>

<p>
Here:
</p>

<ul>
  <li><strong>S(f,m)</strong> = azimuth spectrum at range bin m,</li>
  <li><strong>f</strong> = Doppler frequency variable.</li>
</ul>

<p>
Again, the minus sign in the exponential is the usual Fourier-analysis choice that tests how much of frequency <strong>f</strong> is present.
</p>

<p>
So:
</p>

<ul>
  <li>each Doppler frequency corresponds to an azimuth position,</li>
  <li>combining range and Doppler localizes the target.</li>
</ul>

<p><strong>iso-range ∩ iso-Doppler = one focused image location</strong></p>

<hr>

<h3>Synthetic aperture and link to azimuth compression</h3>

<p>
This is where I really see why SAR works. By revisiting the same point over several pulses, the satellite builds an effective aperture much larger than its physical antenna.
</p>

<p>$$
L_{\text{synthetic}} \approx vT
$$</p>

<p>
Now let <strong>P</strong> be a ground point and <strong>S(n)</strong> the satellite position at pulse index <strong>n</strong>. The distance is:
</p>

<p>$$
R(n)=\|P-S(n)\|
$$</p>

<p>
Locally, around the closest approach, I can approximate this distance by a Taylor expansion:
</p>

<p>$$
R(n)\approx R_0 + a n + b n^2
$$</p>

<p>
Here:
</p>

<ul>
  <li><strong>R(n)</strong> = slant range as a function of pulse index,</li>
  <li><strong>R<sub>0</sub></strong> = reference range,</li>
  <li><strong>a</strong> = linear coefficient,</li>
  <li><strong>b</strong> = quadratic coefficient.</li>
</ul>

<p>
Often, near the point of closest approach, the linear term is small and the quadratic curvature matters a lot. The corresponding phase is:
</p>

<p>$$
\phi(n)=\frac{4\pi}{\lambda}R(n)
$$</p>

<p>
So:
</p>

<p>$$
\phi(n)\approx \frac{4\pi}{\lambda}R_0 + \frac{4\pi a}{\lambda}n + \frac{4\pi b}{\lambda}n^2
$$</p>

<p>
Then the signal contribution is:
</p>

<p>$$
e^{i\phi(n)} \approx e^{i\frac{4\pi}{\lambda}R_0}\,e^{i2\pi f_D n}\,e^{i\beta n^2}
$$</p>

<p>
Here:
</p>

<ul>
  <li><strong>β</strong> = quadratic phase coefficient.</li>
</ul>

<p>
So azimuth compression can be seen in two equivalent ways:
</p>

<ul>
  <li>as Fourier extraction of Doppler frequencies,</li>
  <li>or as coherent refocusing of the phase history generated by the synthetic aperture.</li>
</ul>

<p>
That is why synthetic aperture and azimuth compression are really the same mechanism seen from two points of view.
</p>

<hr>

<h3>Resolution</h3>

<p>
The range resolution is controlled by the chirp bandwidth <strong>B</strong>:
</p>

<p>$$
\delta_{\text{range}} \approx \frac{c}{2B}
$$</p>

<p>
Here:
</p>

<ul>
  <li><strong>δ<sub>range</sub></strong> = range resolution,</li>
  <li><strong>B</strong> = signal bandwidth.</li>
</ul>

<p>
This is a nice result because it says that range resolution does not come from the carrier wavelength directly, but from how much frequency span the chirp covers.
</p>

<p>
The azimuth resolution can be expressed as:
</p>

<p>$$
\delta_{\text{azimuth}} \approx \frac{\lambda R}{2L_{\text{synthetic}}}
$$</p>

<p>
Here:
</p>

<ul>
  <li><strong>δ<sub>azimuth</sub></strong> = azimuth resolution.</li>
</ul>

<p>
So:
</p>

<ul>
  <li>range resolution improves when bandwidth increases,</li>
  <li>azimuth resolution improves when the synthetic aperture gets longer.</li>
</ul>

<hr>

<h3>Detection (convert to intensity)</h3>

<p>
After focusing, the image is still complex. At some point, if the goal is visual interpretation, I convert the complex value into intensity.
</p>

<p>
If
</p>

<p>$$
s=I+iQ
$$</p>

<p>
then
</p>

<p>$$
|s|^2 = I^2 + Q^2
$$</p>

<p>
So detection removes phase and keeps energy.
</p>

<p>
Brightness then reflects backscatter strength, which depends mainly on:
</p>

<ul>
  <li>surface roughness,</li>
  <li>moisture and dielectric properties,</li>
  <li>geometric structure.</li>
</ul>

<hr>

<h3>Geometric projection</h3>

<p>
At this stage, the focused image is still in radar coordinates: range and azimuth. That is not yet a usual ground map.
</p>

<p>
To project it onto Earth coordinates, I use:
</p>

<ul>
  <li>satellite position and timing,</li>
  <li>Doppler information,</li>
  <li>a Digital Elevation Model (DEM).</li>
</ul>

<p>
The point <strong>P</strong> on the ground is obtained by solving simultaneously:
</p>

<ul>
  <li>a range equation,</li>
  <li>a Doppler equation,</li>
  <li>a terrain constraint <strong>P ∈ DEM</strong>.</li>
</ul>

<p>
This is the idea behind <strong>Range-Doppler Terrain Correction</strong>.
</p>

<p>
So I map:
</p>

<p>
(range, azimuth) → (latitude, longitude, elevation)
</p>

<p>
and turn an irregular radar grid into a regular geographic one.
</p>

<hr>

<h2>Errors of measurement</h2>

<h3>Speckle</h3>

<p>
A pixel corresponds to an area on the ground, often on the order of tens of square meters. Inside that area, the surface is not perfectly smooth. There are many small scatterers:
</p>

<ul>
  <li>micro-relief,</li>
  <li>roughness,</li>
  <li>vegetation,</li>
  <li>small random geometric features.</li>
</ul>

<p>
So the return is not one clean echo from one point. It is a coherent sum of many tiny contributions.
</p>

<p>
For one scatterer at distance <strong>R</strong>, the round-trip phase is:
</p>

<p>$$
\phi=\frac{4\pi}{\lambda}R
$$</p>

<p>
If I take λ ≈ 5.6 cm = 0.056 m, then:
</p>

<p>$$
\frac{d\phi}{dR}=\frac{4\pi}{\lambda}\approx 224\ \text{rad/m}
$$</p>

<p>
So even a height variation of 1 mm gives:
</p>

<p>$$
\Delta\phi \approx 224 \times 10^{-3} = 0.224\ \text{rad}
$$</p>

<p>
That means tiny geometric variations already create noticeable phase shifts.
</p>

<p>
If I model the full return inside one pixel as:
</p>

<p>$$
s=\sum_i a_i e^{i\phi_i}
$$</p>

<p>
and if the phases <strong>φ<sub>i</sub></strong> are sufficiently spread and unpredictable, a standard approximation is:
</p>

<p>$$
\phi_i \sim \mathcal{U}(0,2\pi)
$$</p>

<p>
Here:
</p>

<ul>
  <li><strong>a<sub>i</sub></strong> = amplitude of scatterer i,</li>
  <li><strong>φ<sub>i</sub></strong> = phase of scatterer i,</li>
  <li><strong>\(\mathcal{U}(0,2\pi)\)</strong> = uniform distribution on [0, 2π].</li>
</ul>

<p>
Then, because <strong>s</strong> is the sum of many small complex contributions, the central limit theorem gives an approximate complex Gaussian model:
</p>

<p>$$
s \sim \mathcal{CN}(0,\sigma^2)
$$</p>

<p>
That notation means:
</p>

<ul>
  <li><strong>\(\mathcal{CN}\)</strong> = complex normal distribution,</li>
  <li>mean 0,</li>
  <li>variance parameter <strong>σ²</strong>.</li>
</ul>

<p>
The detected intensity is:
</p>

<p>$$
I = |s|^2
$$</p>

<p>
and in the single-look model:
</p>

<p>$$
|s|^2 \sim \sigma^2 \,\mathrm{Exp}(1)
$$</p>

<p>
So I can write:
</p>

<p>$$
I=\sigma^2 \varepsilon
$$</p>

<p>
with
</p>

<p>$$
\varepsilon \sim \mathrm{Exp}(1)
$$</p>

<p>
Here:
</p>

<ul>
  <li><strong>Exp(1)</strong> = exponential distribution of mean 1,</li>
  <li><strong>ε</strong> = multiplicative random factor.</li>
</ul>

<p>
That is the key reason why speckle is called <strong>multiplicative noise</strong>: the observed intensity is the true average backscatter level multiplied by a random factor.
</p>

<h4>How to reduce speckle</h4>

<p>
Typical approaches are:
</p>

<ul>
  <li>spatial averaging,</li>
  <li>multi-temporal averaging,</li>
  <li>adaptive neighborhood filters.</li>
</ul>

<p>
The trade-off is always the same:
</p>

<ul>
  <li>more averaging gives less speckle,</li>
  <li>but it also removes spatial detail or temporal specificity.</li>
</ul>

<p>
Range compression and azimuth compression do not remove speckle, because they focus coherent signal but do not suppress the random phase composition inside each resolution cell. Detection then turns that coherent randomness into visible intensity fluctuations.
</p>

<hr>

<h3>Geometric distortions</h3>

<p>
A radar image is first built in range geometry, not in ordinary map geometry. So terrain shape distorts the image.
</p>

<h4>Foreshortening</h4>

<p>
If a slope faces the radar, points that are actually separated on the ground may have very similar slant ranges. They then appear compressed in the image.
</p>

<p>
This is partly recoverable if the terrain geometry is known.
</p>

<h4>Layover</h4>

<p>
If the top of an object is seen before its base, the object is effectively folded toward the radar in the image.
</p>

<p>
Mathematically, the mapping from ground point to image coordinate is no longer one-to-one:
</p>

<p>$$
P \mapsto (n,m)\ \text{is not injective}
$$</p>

<p>
This is not truly recoverable from one image alone.
</p>

<h4>Shadow</h4>

<p>
A steep slope can block the radar line of sight. Then there is no illuminated point that satisfies the expected geometry.
</p>

<p>
In that case there is effectively no useful solution to the acquisition geometry for the hidden region, so the area appears dark.
</p>

<p>
This is also not recoverable from the same acquisition.
</p>

<hr>

<h3>Radiometric distortions</h3>

<p>
Measured intensity depends not only on the surface, but also on geometry and system effects:
</p>

<ul>
  <li>distance to the satellite,</li>
  <li>incidence angle,</li>
  <li>instrument response and scaling.</li>
</ul>

<p>
So two identical surfaces can produce different measured intensities if observed under different conditions.
</p>

<p>
A standard normalization is:
</p>

<p>$$
\sigma^0 \propto \frac{I R^2}{\cos\theta}
$$</p>

<p>
where:
</p>

<ul>
  <li><strong>σ<sup>0</sup></strong> = normalized radar cross section (sigma naught),</li>
  <li><strong>I</strong> = measured intensity,</li>
  <li><strong>R²</strong> = correction for geometric spreading,</li>
  <li><strong>θ</strong> = incidence angle.</li>
</ul>

<p>
So σ<sup>0</sup> is meant to represent an intrinsic backscatter measure, less dependent on acquisition geometry.
</p>

<hr>

<h3>Resolution vs Pixel size</h3>

<p>
I keep these two notions separate:
</p>

<ul>
  <li><strong>resolution</strong> = ability to distinguish two nearby objects,</li>
  <li><strong>pixel size</strong> = spacing of the sampling grid.</li>
</ul>

<p>
They are related, but not the same thing.
</p>

<hr>

<h3>Interpolation errors</h3>

<p>
When projecting radar geometry to a geographic grid, interpolation assumes some local smoothness. Around:
</p>

<ul>
  <li>sharp edges,</li>
  <li>strong gradients,</li>
  <li>complex terrain transitions,</li>
</ul>

<p>
that assumption becomes weaker, so those values are less trustworthy.
</p>

<hr>

<h3>Coherence loss</h3>

<p>
If I compare two complex SAR observations <strong>s<sub>1</sub></strong> and <strong>s<sub>2</sub></strong>, a standard coherence measure is:
</p>

<p>$$
\gamma = \frac{\mathbb{E}\!\left[s_1\,\overline{s_2}\right]}
{\sqrt{\mathbb{E}[|s_1|^2]\;\mathbb{E}[|s_2|^2]}}
$$</p>

<p>
Again, the bar above <strong>s<sub>2</sub></strong>,
</p>

<p>$$
\overline{s_2}
$$</p>

<p>
means the complex conjugate.
</p>

<p>
Here:
</p>

<ul>
  <li><strong>γ</strong> = coherence,</li>
  <li><strong>\(\mathbb{E}[\cdot]\)</strong> = expectation operator,</li>
  <li><strong>\(\overline{s_2}\)</strong> = complex conjugate of s<sub>2</sub>.</li>
</ul>

<p>
This quantity is useful because:
</p>

<ul>
  <li>the numerator measures how aligned the two complex signals are in phase,</li>
  <li>the denominator normalizes by their powers.</li>
</ul>

<p>
So:
</p>

<ul>
  <li>γ = 1 means perfect coherence,</li>
  <li>γ = 0 means complete decorrelation.</li>
</ul>

<p>
If the scene is unchanged apart from a phase shift, then:
</p>

<p>$$
s_2 \approx s_1 e^{i\phi}
$$</p>

<p>
and coherence stays high. If the scene changes structurally, coherence decreases.
</p>

<p>
This is useful for:
</p>

<ul>
  <li>deformation monitoring,</li>
  <li>elevation estimation in InSAR,</li>
  <li>classification,</li>
  <li>quality masking.</li>
</ul>

<hr>

<h3>Aliasing</h3>

<p>
Aliasing appears when the sampling rate is too low compared with the Doppler content that needs to be represented. Sentinel-1 is designed to avoid that in standard conditions, so it is not usually the main issue in basic interpretation.
</p>

<hr>

<h3>Thermal noise</h3>

<p>
Thermal noise is additive electronic noise, so a simple model is:
</p>

<p>$$
s = s_{\text{signal}} + s_{\text{noise}}
$$</p>

<p>
Here:
</p>

<ul>
  <li><strong>s</strong> = observed signal,</li>
  <li><strong>s<sub>signal</sub></strong> = useful radar return,</li>
  <li><strong>s<sub>noise</sub></strong> = thermal noise contribution.</li>
</ul>

<p>
It mainly affects low-intensity areas by raising the noise floor. In many SAR contexts, it is less visually dominant than speckle, but it still matters.
</p>

<hr>

<h2>Level 1 : Calibration and normalization for product</h2>

<p>
The measured intensity is affected by instrument and system constants:
</p>

<ul>
  <li>antenna gain,</li>
  <li>system losses,</li>
  <li>transmitted power,</li>
  <li>electronics response,</li>
  <li>processing scaling.</li>
</ul>

<p>
So a simplified relation is:
</p>

<p>$$
I_{\text{measured}} = C\, I_{\text{true}}
$$</p>

<p>
where:
</p>

<ul>
  <li><strong>I<sub>measured</sub></strong> = measured intensity,</li>
  <li><strong>I<sub>true</sub></strong> = ideal calibrated intensity before system scaling,</li>
  <li><strong>C</strong> = calibration constant gathering instrument effects.</li>
</ul>

<h3>Sigma naught (σ<sup>0</sup>)</h3>

<p>
The goal of σ<sup>0</sup> is to transform measured intensity into a surface quantity that is more comparable from one place to another.
</p>

<p>
The basic correction is:
</p>

<p>$$
\sigma^0 \propto \frac{I R^2}{\cos\theta}
$$</p>

<p>
Here:
</p>

<ul>
  <li><strong>σ<sup>0</sup></strong> = sigma naught, normalized backscatter,</li>
  <li><strong>I</strong> = measured intensity,</li>
  <li><strong>R</strong> = distance from satellite to target,</li>
  <li><strong>θ</strong> = incidence angle.</li>
</ul>

<p>
So I can think of σ<sup>0</sup> as a geometry-normalized backscatter.
</p>

<h3>Gamma naught (γ<sup>0</sup>)</h3>

<p>
The quantity σ<sup>0</sup> still assumes a flat reference surface. If the local terrain is sloped, a better normalization uses the local incidence angle:
</p>

<p>$$
\gamma^0 \propto \frac{I R^2}{\cos\theta_{\text{local}}}
$$</p>

<p>
where:
</p>

<ul>
  <li><strong>γ<sup>0</sup></strong> = gamma naught, terrain-adjusted backscatter,</li>
  <li><strong>θ<sub>local</sub></strong> = local incidence angle derived from the DEM.</li>
</ul>

<p>
So γ<sup>0</sup> is useful when I want to reduce terrain-induced brightness bias.
</p>

<hr>

<h2>Level 2 : Backscatter physics, features, time series, and masking</h2>

<p>
At this stage, I no longer look at the signal as raw radar measurement only. I now have a calibrated backscatter quantity, and I want to interpret it physically.
</p>

<p>
So, very roughly, I can think of one pixel as:
</p>

<p>$$
\text{pixel} \approx \gamma^0
$$</p>

<p>
This does not mean the pixel has only one meaning. On the contrary, it means several physical causes are mixed together in one value, and I now want to separate them as much as possible.
</p>

<p>
A compact way to write that is:
</p>

<p>$$
\gamma^0 = f(\text{roughness},\text{moisture},\text{structure})
$$</p>

<p>
Here:
</p>

<ul>
  <li><strong>\(\gamma^0\)</strong> = terrain-normalized backscatter,</li>
  <li><strong>roughness</strong> = how irregular the surface is relative to the radar wavelength,</li>
  <li><strong>moisture</strong> = mainly dielectric response, often linked to water content,</li>
  <li><strong>structure</strong> = whether the target behaves more like a surface, a volume, or a strong multi-bounce reflector.</li>
</ul>

<hr>

<h3>Backscatter physics</h3>

<h4>Roughness</h4>

<p>
Roughness is relative to wavelength. For Sentinel-1, the wavelength is about:
</p>

<p>$$
\lambda \approx 5.6 \text{ cm}
$$</p>

<p>
So roughness is not an absolute notion. A surface that looks smooth at meter scale can still be rough at centimeter scale from the point of view of the radar.
</p>

<p>
Because the incidence angle is often in the range 20°–45°, a surface that is smooth relative to the wavelength tends to deflect the wave away from the sensor. In that case, the return to the antenna is weak.
</p>

<p>
A surface that is rough relative to the wavelength scatters energy in many directions, so part of that scattered energy comes back to the radar, and the return becomes stronger.
</p>

<p>
So in practice:
</p>

<ul>
  <li>smooth surface → more specular behavior → weaker return,</li>
  <li>rough surface → more diffuse scattering → stronger return.</li>
</ul>

<p>
This also connects to the earlier phase discussion. A small change in height already changes the phase significantly:
</p>

<p>$$
\phi = \frac{4\pi}{\lambda}R
$$</p>

<p>
so very small geometric variations inside a pixel can completely change the coherent sum.
</p>

<p>
Another important correction to intuition is that backscatter is <strong>directional</strong>, not isotropic. The radar does not just receive “whatever is reflected”; it receives only the part that comes back along its own line of sight.
</p>

<h4>Moisture</h4>

<p>
Moisture mainly changes dielectric properties. Water usually makes the interaction with the radar stronger.
</p>

<p>
So, in a simplified way:
</p>

<ul>
  <li>dry soil → weaker interaction,</li>
  <li>wet soil → stronger interaction.</li>
</ul>

<p>
Of course, geometry and roughness still matter, so moisture is not read directly from one pixel value alone. But it is one of the major drivers of backscatter intensity.
</p>

<h4>Structure</h4>

<p>
Structure asks a different question: is the target mainly 2D, mainly 3D, or made of shapes that create strong multi-bounce effects?
</p>

<p>
Three standard cases are:
</p>

<ul>
  <li><strong>surface scattering</strong> = mostly one reflection on a surface, typical of bare soil or smooth fields,</li>
  <li><strong>volume scattering</strong> = many internal interactions, typical of vegetation and forest canopies,</li>
  <li><strong>double bounce</strong> = repeated reflections between surfaces with a favorable geometry, typical of urban structures.</li>
</ul>

<p>
In a vegetation canopy, for example, the signal can bounce multiple times inside leaves, branches, stems, and the ground. That produces a more complex return than a simple flat-surface reflection.
</p>

<hr>

<h3>Polarization (VV vs VH)</h3>

<p>
The radar wave has a direction of oscillation, so polarization gives extra information about the target.
</p>

<ul>
  <li><strong>VV</strong> = same polarization at emission and reception,</li>
  <li><strong>VH</strong> = vertical at emission, horizontal at reception.</li>
</ul>

<p>
A smooth or simple surface tends to preserve polarization more easily, so VV often remains stronger while VH stays weak.
</p>

<p>
A complex structure, especially vegetation, tends to scramble or depolarize the wave, so VH becomes stronger.
</p>

<p>
So a useful practical reading is:
</p>

<ul>
  <li>VV → more linked to surface + oriented structure,</li>
  <li>VH → more linked to complexity, volume scattering, and depolarization.</li>
</ul>

<h4>Typical effects</h4>

<ul>
  <li><strong>Water</strong>: smooth, specular, very dark.</li>
  <li><strong>Crops</strong>: moderate roughness, volume effects, temporal change.</li>
  <li><strong>Forest</strong>: strong volume scattering, strong depolarization, often bright in VH.</li>
  <li><strong>Urban</strong>: strong double bounce, often very bright, especially in VV.</li>
</ul>

<hr>

<h3>Feature engineering</h3>

<p>
Once I accept that one calibrated pixel can mix several causes, the next step is to build transformations that separate them a bit better.
</p>

<p>
So instead of using only one raw backscatter value, I build features.
</p>

<p>
The main families I use are:
</p>

<ul>
  <li>raw channels (VV, VH),</li>
  <li>ratios (such as VV/VH),</li>
  <li>log-transformed values in dB,</li>
  <li>temporal features.</li>
</ul>

<h4>Raw channels (VV, VH)</h4>

<p>
From Sentinel-1, I often start with the raw calibrated channels:
</p>

<ul>
  <li>VV,</li>
  <li>VH.</li>
</ul>

<p>
I interpret them as complementary views of the same target:
</p>

<ul>
  <li>VV keeps more of the original polarization, so it is sensitive to surface and some structured reflectors,</li>
  <li>VH is cross-polarized, so it is more sensitive to complexity and volume scattering.</li>
</ul>

<p>
So already at this stage:
</p>

<ul>
  <li>high VV with low VH can suggest smooth or strongly oriented reflectors,</li>
  <li>higher VH can suggest vegetation or structural complexity.</li>
</ul>

<h4>Ratio</h4>

<p>
A very common ratio is:
</p>

<p>$$
\frac{VV}{VH}
$$</p>

<p>
or, in practice, often its logarithmic version.
</p>

<p>
The point of a ratio is that some global scaling effects cancel out or at least become weaker:
</p>

<ul>
  <li>part of the global intensity scale,</li>
  <li>some moisture-related common effects,</li>
  <li>some geometry-related common effects.</li>
</ul>

<p>
So the ratio helps isolate structural differences.
</p>

<p>
A rough interpretation is:
</p>

<ul>
  <li>high VV/VH → smoother or more urban-like / more polarization-preserving targets,</li>
  <li>low VV/VH → more vegetation-like / more depolarizing targets.</li>
</ul>

<h4>Log transformation</h4>

<p>
Backscatter values are often expressed in decibels:
</p>

<p>$$
\gamma^0_{\text{dB}} = 10 \log_{10}(\gamma^0)
$$</p>

<p>
and similarly for VV or VH channels.
</p>

<p>
This is useful for several reasons:
</p>

<ul>
  <li>the dynamic range becomes easier to visualize,</li>
  <li>multiplicative effects become additive in log scale,</li>
  <li>differences through time become easier to interpret than raw ratios.</li>
</ul>

<p>
For example, if:
</p>

<p>$$
I = \sigma^2 \varepsilon
$$</p>

<p>
with multiplicative speckle factor \( \varepsilon \), then taking the log gives:
</p>

<p>$$
\log I = \log(\sigma^2) + \log(\varepsilon)
$$</p>

<p>
So in log scale, the multiplicative noise becomes additive. This is often easier to handle statistically.
</p>

<h4>Temporal features</h4>

<p>
One image is often difficult to interpret in isolation. Unlike optical imagery, many SAR values are strongly relative to the acquisition context, so one of the best things to do is to compare a pixel through time.
</p>

<p>
Common temporal features are:
</p>

<ul>
  <li><strong>mean over time</strong> → reduces speckle and gives a more stable central value,</li>
  <li><strong>difference over time</strong> → detects change,</li>
  <li><strong>variance over time</strong> → measures stability versus activity.</li>
</ul>

<p>
If I have a time series \( x_1, x_2, \dots, x_N \), then:
</p>

<p>$$
\mu = \frac{1}{N}\sum_{t=1}^{N} x_t
$$</p>

<p>$$
\Delta = x_{t_2} - x_{t_1}
$$</p>

<p>$$
\mathrm{Var}(x) = \frac{1}{N}\sum_{t=1}^{N}(x_t-\mu)^2
$$</p>

<p>
Here:
</p>

<ul>
  <li><strong>μ</strong> = temporal mean,</li>
  <li><strong>Δ</strong> = temporal difference between two dates,</li>
  <li><strong>Var(x)</strong> = temporal variance.</li>
</ul>

<p>
Interpretation:
</p>

<ul>
  <li>stable built structures → low variance,</li>
  <li>dynamic crops / flood / rain-affected surfaces → higher variance,</li>
  <li>sudden temporal drop or rise → possible flooding, deforestation, or moisture event.</li>
</ul>

<h4>Typical feature signatures</h4>

<ul>
  <li><strong>Vegetation</strong>: VH high, VV/VH low, temporal variation often high.</li>
  <li><strong>Water</strong>: VV very low, VH very low, usually stable over time if the water body remains present and smooth.</li>
  <li><strong>Urban</strong>: high VV, often high VV/VH, relatively stable over time.</li>
</ul>

<hr>

<h3>Time series and stability</h3>

<p>
This is an important point for interpretation: one SAR image alone is often hard to read. What is “bright” or “dark” depends strongly on the local context, geometry, season, and target structure.
</p>

<p>
So in practice, I often compare:
</p>

<ul>
  <li>a pixel to itself through time,</li>
  <li>or a pixel to its neighborhood through time.</li>
</ul>

<p>
This gives a temporal signature.
</p>

<h4>Temporal signatures</h4>

<ul>
  <li><strong>Crops</strong>: periodic changes linked to growth cycles and harvest,</li>
  <li><strong>Water</strong>: consistently low backscatter when smooth,</li>
  <li><strong>Urban</strong>: relatively stable and high.</li>
</ul>

<h4>Coherence</h4>

<p>
If I still have access to complex SAR observations, I can also use coherence:
</p>

<p>$$
\gamma = \frac{\mathbb{E}[s_1 \overline{s_2}]}{\sqrt{\mathbb{E}[|s_1|^2]\mathbb{E}[|s_2|^2]}}
$$</p>

<p>
Here:
</p>

<ul>
  <li><strong>γ</strong> = coherence,</li>
  <li><strong>s<sub>1</sub>, s<sub>2</sub></strong> = two complex SAR observations,</li>
  <li><strong>\(\overline{s_2}\)</strong> = complex conjugate of \(s_2\),</li>
  <li><strong>\(\mathbb{E}[\cdot]\)</strong> = expectation or local averaging operator.</li>
</ul>

<p>
Coherence measures how stable the phase relation is between two acquisitions.
</p>

<ul>
  <li>γ close to 1 → very stable scene,</li>
  <li>γ close to 0 → strongly changed or decorrelated scene.</li>
</ul>

<p>
This is useful for:
</p>

<ul>
  <li>deformation,</li>
  <li>change detection,</li>
  <li>quality masking,</li>
  <li>interferometric analysis.</li>
</ul>

<hr>

<h3>Masking</h3>

<p>
At Level 2, I also need to decide which pixels should not be analyzed at all. The goal is to transform unreliable measurements into explicit <strong>noData</strong> or masked pixels instead of pretending they contain useful information.
</p>

<p>
So I usually think in terms of a few standard masks.
</p>

<h4>Shadow mask</h4>

<p>
Shadow areas are regions that the radar simply cannot see because terrain blocks the line of sight.
</p>

<p>
These can be estimated from:
</p>

<ul>
  <li>radar geometry,</li>
  <li>incidence angle,</li>
  <li>DEM.</li>
</ul>

<h4>Layover mask</h4>

<p>
Layover is not just “difficult” data, it is geometrically corrupted data: multiple elevations or structures can collapse into the same image location.
</p>

<p>
This can be detected using:
</p>

<ul>
  <li>slope information,</li>
  <li>radar viewing geometry,</li>
  <li>DEM-derived local terrain orientation.</li>
</ul>

<h4>Noise floor mask</h4>

<p>
At very low signal levels, thermal noise can dominate. In that regime, the measured backscatter is no longer really informative.
</p>

<p>
So one can use a threshold such as:
</p>

<p>$$
\gamma^0 < \tau_{\text{noise}}
$$</p>

<p>
to mark unreliable low-signal pixels.
</p>

<p>
Here:
</p>

<ul>
  <li><strong>\(\tau_{\text{noise}}\)</strong> = chosen noise-floor threshold.</li>
</ul>

<h4>Coherence or quality mask</h4>

<p>
If coherence or another quality indicator is available, it can also be used as a mask:
</p>

<p>$$
\gamma < \tau_{\text{coh}}
$$</p>

<p>
meaning that very decorrelated pixels are flagged as unreliable for phase-sensitive or temporal analysis.
</p>

<h4>Incidence-angle mask</h4>

<p>
Some analyses also remove pixels observed at too extreme incidence angles, because interpretation becomes less stable there.
</p>

<p>
So there can also be a mask based on:
</p>

<p>$$
\theta \notin [\theta_{\min},\theta_{\max}]
$$</p>

<p>
if I want to keep only a reliable angular range.
</p>

<hr>

<h3>DEM sources</h3>

<p>
The DEM is not only for geocoding. It is also useful for:
</p>

<ul>
  <li>computing local slope,</li>
  <li>computing the local surface normal,</li>
  <li>deriving the local incidence angle,</li>
  <li>building shadow and layover masks.</li>
</ul>

<p>
Typical DEM sources are:
</p>

<ul>
  <li><strong>SRTM</strong> (about 30 m resolution),</li>
  <li><strong>Copernicus DEM</strong> (10 m or 30 m depending on product),</li>
  <li><strong>ASTER GDEM</strong>.</li>
</ul>

<hr>

<h3>Summary of Level 2 logic</h3>

<p>
So the logic at Level 2 is:
</p>

<ul>
  <li>start from calibrated backscatter, often γ<sup>0</sup>,</li>
  <li>interpret it through roughness, moisture, and structure,</li>
  <li>use polarization and engineered features to separate causes,</li>
  <li>use time series to stabilize interpretation,</li>
  <li>and mask pixels that are not physically reliable enough to analyze.</li>
</ul>

<p>
So at this point the image is no longer just “a radar image”. It becomes a physically interpretable object, but only if I keep in mind that one pixel value is always a mixture of several causes and several acquisition effects.
</p>

<h2>Querying Level-1 Products</h2>

<h3>What is a scene? What is a product?</h3>

<p>
Before going into how Sentinel-1 data is stored, I need to clarify what I am actually manipulating.
</p>

<p>
A <strong>scene</strong> is the physical acquisition: it corresponds to what the satellite observes continuously over a given time interval while moving along its orbit.
</p>

<p>
So the satellite:
</p>

<ul>
  <li>moves along its trajectory,</li>
  <li>emits pulses continuously,</li>
  <li>records the backscattered signal over a continuous swath.</li>
</ul>

<p>
This continuous chunk of acquisition (in space and time) is what I call a scene.
</p>

<p>
A <strong>product</strong> is the processed version of that scene.
</p>

<p>
It means:
</p>

<ul>
  <li>the signal has been focused (range + azimuth compression),</li>
  <li>organized,</li>
  <li>calibrated,</li>
  <li>and packaged with all the metadata needed to interpret it.</li>
</ul>

<p>
So:
</p>

<p><strong>
scene = physical acquisition<br>
product = processed + structured dataset
</strong></p>

<p>
In practice, when I download Sentinel-1 data, I always manipulate <strong>products</strong>.
</p>

<hr>

<h3>Reminder: what is a tile (and the tile trap)</h3>

<p>
In many Earth Observation datasets (for example Sentinel-2), data is distributed as <strong>tiles</strong>.
</p>

<p>
A tile is simply:
</p>

<p><strong>
a fixed geographic square (in latitude / longitude coordinates)
</strong></p>

<p>
This works well for optical data because:
</p>

<ul>
  <li>pixels are already aligned with the Earth surface,</li>
  <li>each pixel directly corresponds to a ground location.</li>
</ul>

<p>
So it is natural to cut the Earth into a grid and distribute data tile by tile.
</p>

<p>
This leads to a common mistake (what I call the <strong>“tile trap”</strong>):
</p>

<p>
trying to think that Sentinel-1 data should also be handled as geographic tiles.
</p>

<p>
This is not correct.
</p>

<hr>

<h3>Why Sentinel-1 is not stored in tiles</h3>

<p>
Sentinel-1 does not measure directly in geographic coordinates.
</p>

<p>
It measures in radar geometry:
</p>

<ul>
  <li><strong>range</strong> = distance to the satellite,</li>
  <li><strong>azimuth</strong> = direction along the satellite motion.</li>
</ul>

<p>
So the native coordinate system is:
</p>

<p><strong>(range, azimuth)</strong></p>

<p>
not:
</p>

<p><strong>(latitude, longitude)</strong></p>

<p>
The acquisition is a continuous swath following the satellite trajectory.
</p>

<p>
If I tried to cut it into tiles:
</p>

<ul>
  <li>I would break the acquisition geometry,</li>
  <li>I would break phase continuity (which is essential for SAR),</li>
  <li>I would complicate or even break advanced processing.</li>
</ul>

<p>
So Sentinel-1 keeps a <strong>scene-based organization</strong>:
</p>

<p><strong>
one acquisition → one product
</strong></p>

<hr>

<h3>Important note on acquisition consistency</h3>

<p>
For many analyses (time series, change detection, interferometry), acquisitions must be consistent.
</p>

<p>
In practice, this usually means:
</p>

<ul>
  <li>same acquisition mode (IW, EW, SM, ...),</li>
  <li>same orbit direction (ascending or descending),</li>
  <li>often similar orbit geometry.</li>
</ul>

<p>
Otherwise, differences in geometry can dominate the signal.
</p>

<p>
I will not go deeper into this here, but it is something important to keep in mind.
</p>

<hr>

<h3>What is a Level-1 product?</h3>

<p>
At Level-1, the signal has already been focused and organized.
</p>

<p>
But the result is not just an image.
</p>

<p>
It is a full dataset that contains:
</p>

<ul>
  <li>the image data,</li>
  <li>the acquisition geometry,</li>
  <li>the calibration information,</li>
  <li>and all metadata needed to interpret everything correctly.</li>
</ul>

<p>
This dataset is stored using a standard format called:
</p>

<p><strong>SAFE (Standard Archive Format for Europe)</strong></p>

<p>
So the correct mental model is:
</p>

<p><strong>
one Level-1 product = one SAFE directory = one self-contained radar dataset
</strong></p>

<hr>

<h3>Global structure of a SAFE product</h3>

<p>
At the top level of the SAFE directory, the central file is:
</p>

<p><code>manifest.safe</code></p>

<p>
This file is an XML manifest. I can think of it as the entry point of the product.
</p>

<p>
It:
</p>

<ul>
  <li>lists all files contained in the product,</li>
  <li>describes their role,</li>
  <li>and links metadata to measurement data.</li>
</ul>

<p>
So:
</p>

<p><strong>
manifest.safe = index + structure of the product
</strong></p>

<hr>

<h3>Product naming convention</h3>

<p>
Each SAFE folder has a standardized name that already encodes key metadata.
</p>

<p><code>
S1A_IW_SLC__1SDV_20240301T052345_20240301T052412_052233_065A1B_1234.SAFE
</code></p>

<p>
I read it block by block:
</p>

<ul>
  <li><code>S1A</code> → satellite (Sentinel-1A)</li>
  <li><code>IW</code> → acquisition mode</li>
  <li><code>SLC</code> or <code>GRD</code> → product type</li>
  <li><code>1</code> → processing level</li>
  <li><code>S</code> → product class</li>
  <li><code>DV</code> → polarization mode</li>
  <li>timestamps → sensing start / stop time</li>
  <li>orbit number → absolute orbit index</li>
  <li>data-take ID → acquisition identifier</li>
  <li>last block → unique product identifier</li>
</ul>

<p>
So even before opening the product, I already know:
</p>

<ul>
  <li>how it was acquired,</li>
  <li>when,</li>
  <li>with which geometry and polarization.</li>
</ul>

<hr>

<h3>Acquisition modes</h3>

<p>
The acquisition mode defines how the radar scans the ground:
</p>

<ul>
  <li><strong>IW (Interferometric Wide)</strong> → most common, balanced resolution and coverage</li>
  <li><strong>EW (Extra Wide)</strong> → larger coverage, lower resolution</li>
  <li><strong>SM (Stripmap)</strong> → smaller swath, higher resolution</li>
  <li><strong>WV (Wave)</strong> → specialized ocean measurements</li>
</ul>

<p>
So:
</p>

<p><strong>
mode = trade-off between coverage and resolution
</strong></p>

<hr>

<h3>Product types</h3>

<ul>
  <li>
    <strong>SLC (Single Look Complex)</strong>
    <ul>
      <li>complex signal (amplitude + phase)</li>
      <li>preserves full information</li>
      <li>used for advanced processing (e.g. interferometry)</li>
    </ul>
  </li>

  <li>
    <strong>GRD (Ground Range Detected)</strong>
    <ul>
      <li>intensity image (phase removed)</li>
      <li>already projected in ground-range geometry</li>
      <li>easier to use for most applications</li>
    </ul>
  </li>
</ul>

<p>
So:
</p>

<ul>
  <li>SLC = full signal</li>
  <li>GRD = interpreted image</li>
</ul>

<hr>

<h3>Main folders inside the SAFE product</h3>

<ul>
  <li><code>measurement/</code></li>
  <li><code>annotation/</code></li>
  <li><code>preview/</code></li>
  <li><code>support/</code></li>
</ul>

<p>
I can think of them like this:
</p>

<ul>
  <li><code>measurement/</code> → the radar signal values</li>
  <li><code>annotation/</code> → how to interpret the signal</li>
  <li><code>preview/</code> → quicklook images</li>
  <li><code>support/</code> → schemas and validation files</li>
</ul>

<hr>

<h3>Measurement vs annotation (key idea)</h3>

<p>
The <code>measurement/</code> folder contains the actual raster data (GeoTIFF files).
</p>

<p>
The <code>annotation/</code> folder contains XML files that describe:
</p>

<ul>
  <li>geometry,</li>
  <li>Doppler information,</li>
  <li>timing,</li>
  <li>calibration,</li>
  <li>noise.</li>
</ul>

<p>
So:
</p>

<p><strong>
measurement = what is measured<br>
annotation = how to interpret it
</strong></p>

<p>
Without annotation, the image alone is not sufficient to understand the data correctly.
</p>

<hr>

<h3>Short summary</h3>

<ul>
  <li>container → one <code>.SAFE</code> folder</li>
  <li>entry point → <code>manifest.safe</code></li>
  <li>image data → GeoTIFF files in <code>measurement/</code></li>
  <li>metadata → XML files in <code>annotation/</code></li>
  <li>preview → quicklook images</li>
  <li>main identifier → SAFE product name</li>
</ul>

<p>
So a Level-1 product is not just an image, but a complete radar dataset that contains both the signal and everything needed to interpret it.
</p>
<h2>Further Reading</h2>

<ul>
  <li>
    <a href="https://www.esa.int/Applications/Observing_the_Earth/Copernicus/Sentinel-1" target="_blank">
      ESA Sentinel-1 Mission Overview
    </a>
  </li>

  <li>
    <a href="https://step.esa.int/docs/tutorials/S1TBX%20SAR%20Basics%20Tutorial.pdf" target="_blank">
      ESA SAR Basics Tutorial (SNAP Toolbox)
    </a>
  </li>

  <li>
    <a href="https://earthdata.nasa.gov/s3fs-public/2025-04/SARHB_FullRes_2019.pdf" target="_blank">
      NASA SAR Handbook (Full Guide)
    </a>
  </li>

  <li>
    <a href="https://learn.arcgis.com/en/projects/process-sentinel-1-sar-data/" target="_blank">
      ArcGIS Tutorial – Process Sentinel-1 SAR Data
    </a>
  </li>

  <li>
    <a href="https://step.esa.int/main/toolboxes/snap/" target="_blank">
      ESA SNAP Toolbox (Official Processing Software)
    </a>
  </li>

  <li>
    <a href="https://sentinels.copernicus.eu/web/sentinel/user-guides/sentinel-1-sar" target="_blank">
      Copernicus Sentinel-1 User Guide
    </a>
  </li>

  <li>
    <a href="https://sentinels.copernicus.eu/documents/247904/1877131/Sentinel-1-Product-Specification" target="_blank">
      Sentinel-1 Product Specification (SAFE, SLC, GRD)
    </a>
  </li>

  <li>
    <a href="https://sentinels.copernicus.eu/documents/247904/1877131/Sentinel-1-Level-1-Product-Definition" target="_blank">
      Sentinel-1 Level-1 Product Definition
    </a>
  </li>

  <li>
    <a href="https://forum.step.esa.int/" target="_blank">
      ESA STEP Forum (Community Discussions and Practical Help)
    </a>
  </li>

  <li>
    <a href="https://www.researchgate.net/publication/352093249_Sentinel-1_Level_1_Detailed_Algorithm_Definition" target="_blank">
      Sentinel-1 Level-1 Detailed Algorithm Definition (Advanced)
    </a>
  </li>
</ul>
