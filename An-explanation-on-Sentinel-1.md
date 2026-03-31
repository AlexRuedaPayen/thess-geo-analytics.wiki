<h1>SENTINEL 1</h1>

<h2>Introduction</h2>

<h3>The Satellite</h3>

<p>
Sentinel-1 is a satellite that acquires information by emitting radar waves and measuring how they come back after interacting with the Earth's surface.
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

<h2>Level 2 : Backscatter physics</h2>

<p>
Once the image is calibrated, I can interpret the backscatter as depending mainly on three drivers:
</p>

<p>$$
\gamma^0 = f(\text{roughness}, \text{moisture}, \text{structure})
$$</p>

<p>
Here:
</p>

<ul>
  <li><strong>γ<sup>0</sup></strong> = calibrated backscatter used as an explanatory variable,</li>
  <li><strong>f</strong> = abstract relationship linking physical surface properties to the observed signal.</li>
</ul>

<h3>Roughness</h3>

<p>
Roughness is always relative to wavelength. For Sentinel-1, the radar wavelength is about 5.6 cm, so a surface that is smooth at meter scale may still be rough at centimeter scale.
</p>

<ul>
  <li>smooth surface → mostly specular reflection → weak return to the radar,</li>
  <li>rough surface → more diffuse scattering → stronger return.</li>
</ul>

<p>
So backscatter is directional, not isotropic.
</p>

<h3>Moisture</h3>

<p>
Moisture changes dielectric properties. In simple terms:
</p>

<ul>
  <li>dry soil usually interacts less strongly,</li>
  <li>wet soil often produces stronger returns.</li>
</ul>

<h3>Structure</h3>

<p>
Structure tells me whether the target behaves more like:
</p>

<ul>
  <li>a surface,</li>
  <li>a volume,</li>
  <li>or a set of strong reflectors causing multiple bounces.</li>
</ul>

<p>
Examples:
</p>

<ul>
  <li><strong>surface scattering</strong>: bare soil, water under some conditions, flat fields,</li>
  <li><strong>volume scattering</strong>: vegetation canopies, forest,</li>
  <li><strong>double bounce</strong>: urban areas, buildings, trunks over ground.</li>
</ul>

<h3>Polarization (VV vs VH)</h3>

<p>
Polarization adds another way to read physical structure:
</p>

<ul>
  <li><strong>VV</strong> often stays strong when the target preserves the incoming polarization,</li>
  <li><strong>VH</strong> becomes stronger when the target depolarizes the wave, which often happens in complex vegetation structure.</li>
</ul>

<p>
Typical interpretations:
</p>

<ul>
  <li><strong>Water</strong>: usually smooth and specular, so very dark.</li>
  <li><strong>Crops</strong>: moderate roughness, temporal change, mixed scattering.</li>
  <li><strong>Forest</strong>: strong volume scattering, often strong VH.</li>
  <li><strong>Urban</strong>: strong double-bounce, often very bright, especially in VV.</li>
</ul>

<hr>

<h3>How the Level-1 data is actually stored</h3>

<p>
At the end of Level-1 processing, the result is not stored as one single image file.
It is packaged as one complete <strong>SAFE product folder</strong>.
This SAFE structure is the standard Sentinel packaging format: it contains the image data itself, the metadata, the calibration information, previews, and the file that describes how all of these pieces are linked together.
</p>

<p>
So for me, the right way to think about it is:
</p>

<p>
<strong>one Level-1 product = one SAFE directory = one self-described radar product</strong>
</p>

<p>
At the top level of that SAFE directory, the central file is:
</p>

<p><code>manifest.safe</code></p>

<p>
This file is an XML manifest. It is the global entry point of the product: it lists the product metadata, references the measurement files, references the annotation files, and describes the internal organization of the package. In SAFE terminology, it contains things such as the metadata section and the data object section, which point to the physical files stored inside the product.
</p>

<hr>

<h4>Top-level product name</h4>

<p>
The SAFE folder itself has a long standardized name.
A typical Level-1 Sentinel-1 product name looks like:
</p>

<p><code>S1A_IW_SLC__1SDV_20240301T052345_20240301T052412_052233_065A1B_1234.SAFE</code></p>

<p>
I read it block by block:
</p>

<ul>
  <li><code>S1A</code> = the satellite unit (for example Sentinel-1A)</li>
  <li><code>IW</code> = the acquisition mode, here Interferometric Wide swath</li>
  <li><code>SLC</code> or <code>GRD</code> = the Level-1 product type</li>
  <li><code>1</code> = the processing level</li>
  <li><code>S</code> = the product class</li>
  <li><code>DV</code>, <code>SV</code>, etc. = the polarization mode</li>
  <li>first timestamp = sensing start time</li>
  <li>second timestamp = sensing stop time</li>
  <li>next numeric block = absolute orbit number</li>
  <li>next hexadecimal block = mission data-take ID</li>
  <li>last 4-character hexadecimal block = product unique identifier</li>
</ul>

<p>
For Level-1 products, the main types are especially:
</p>

<ul>
  <li><code>SLC</code> = Single Look Complex</li>
  <li><code>GRD</code> = Ground Range Detected</li>
</ul>

<hr>

<h4>Main folders inside the SAFE product</h4>

<p>
Inside the SAFE folder, the product is usually organized with a few main subfolders.
The most important ones are:
</p>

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
  <li><code>measurement/</code> = the radar image values themselves</li>
  <li><code>annotation/</code> = the metadata that explains the measurement files</li>
  <li><code>preview/</code> = quicklook images and display-oriented files</li>
  <li><code>support/</code> = schemas and support information used to validate or interpret the package</li>
</ul>

<hr>

<h4>What is in the measurement folder</h4>

<p>
The actual radar image data is stored in <code>measurement/</code>.
For Sentinel-1 Level-1, these measurement datasets are stored as <strong>GeoTIFF files</strong>.
</p>

<p>
The meaning depends on the Level-1 product type:
</p>

<ul>
  <li><strong>SLC</strong>: the data are still <strong>complex</strong>, so they preserve amplitude and phase</li>
  <li><strong>GRD</strong>: the data are <strong>detected</strong>, so they mainly represent intensity-type image values in ground-range geometry</li>
</ul>

<p>
So in practice:
</p>

<ul>
  <li>SLC is the product to use when phase matters</li>
  <li>GRD is the product to use when I mainly want a radar image already turned into detected ground-range data</li>
</ul>

<p>
For TOPSAR SLC products, there is typically one measurement file per swath and per polarization. GRD products are less fragmented because they are already detected and merged in a simpler image form.
</p>

<hr>

<h4>What is in the annotation folder</h4>

<p>
The <code>annotation/</code> folder contains XML metadata files that describe how to interpret the image data.
This is where the product becomes really self-explained.
</p>

<p>
These annotation files include, among other things:
</p>

<ul>
  <li>general product information,</li>
  <li>image annotation,</li>
  <li>Doppler information,</li>
  <li>geolocation grid information,</li>
  <li>antenna pattern information,</li>
  <li>swath timing information,</li>
  <li>calibration information,</li>
  <li>noise information.</li>
</ul>

<p>
So the idea is:
</p>

<ul>
  <li>the measurement file stores the raster values,</li>
  <li>the annotation files explain the acquisition geometry, calibration, timing, and interpretation rules for those values.</li>
</ul>

<hr>

<h4>Internal file names</h4>

<p>
The SAFE folder name is the high-level product name.
Inside the product, the individual files also follow a naming convention, usually in lower-case with hyphen-separated fields.
</p>

<p>
So there are really two naming levels:
</p>

<ul>
  <li>the <strong>product name</strong> of the SAFE directory</li>
  <li>the <strong>component file names</strong> inside that directory</li>
</ul>

<p>
This means that when I identify a Sentinel-1 Level-1 product, the main external identifier is usually the SAFE folder name itself, while the internal files are the technical components referenced by <code>manifest.safe</code>.
</p>

<hr>

<h4>What metadata matters most in practice</h4>

<p>
When I open a Level-1 product, the metadata I usually care about first is:
</p>

<ul>
  <li>mission and satellite unit (<code>S1A</code>, etc.)</li>
  <li>acquisition mode (<code>IW</code>, <code>EW</code>, <code>SM</code>, ...)</li>
  <li>product type (<code>SLC</code> or <code>GRD</code>)</li>
  <li>polarization mode</li>
  <li>sensing start and stop times</li>
  <li>absolute orbit number</li>
  <li>data-take identifier</li>
  <li>calibration metadata</li>
  <li>geolocation grid</li>
  <li>Doppler and timing metadata</li>
</ul>

<p>
So the product name already tells me a lot before I even open the annotation files, and then the XML metadata refines everything needed for actual processing.
</p>

<hr>

<h4>Short summary</h4>

<p>
So at the end of Level-1, the data is stored like this:
</p>

<ul>
  <li><strong>container</strong>: one <code>.SAFE</code> folder</li>
  <li><strong>global manifest</strong>: <code>manifest.safe</code></li>
  <li><strong>image data</strong>: GeoTIFF files in <code>measurement/</code></li>
  <li><strong>metadata</strong>: XML files in <code>annotation/</code></li>
  <li><strong>preview</strong>: quicklook files in <code>preview/</code></li>
  <li><strong>support</strong>: schema/support files in <code>support/</code></li>
  <li><strong>main identifier</strong>: the SAFE product name itself</li>
</ul>

<p>
So the final Level-1 result is not just “an image”, but really a structured radar product with both the measurements and everything needed to interpret them correctly.
</p>