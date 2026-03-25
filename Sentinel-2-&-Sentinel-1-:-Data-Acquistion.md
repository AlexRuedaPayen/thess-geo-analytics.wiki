## Sentinel 2 & 1 

Two satellites, orbiting over the Earth at ~700–800 km above ground, non-stationary, making a full Earth orbit every ~100 minutes and sweeping all Earth through a swath every ~4–5 days at mid latitude.

Speed: ~7.5 km/s

$$
v \approx 7.5 \text{ km/s}
$$

Sun-synchronous, meaning it will always register at ~10:30 a.m. local solar time (for Sentinel-2 descending passes).

Can be:
- ascending (south → north)
- descending (north → south)

(the important point is constant local solar time for a given location)

---

### Why 10:30?

- good sunlight  
- fewer shadows  
- stable reflectance  
- low cloud formation (more frequent in the afternoon, haze dissipation)  
- avoids pixel saturation for Sentinel 2  

---

Constellation’s platform (satellites) follow the same route but are at different progress points.

---

## Wave

A field is:

a function describing how a quantity behaves at every point in space:

$$
F(x, y, z, t)
$$

---

Here we tackle interest in two waves:

- light (light is both wave and particle, as shown by Young’s experiment)
- electromagnetic (a perturbation of the electromagnetic field, which determines how a charged particle would move and what energy it would acquire)

Energy of light:

$$
E = h\nu
$$

and:

$$
c = \lambda \nu
$$

---

At a macroscopic level, a wave is a regular perturbation of the state of space.

---

Imagine you have a fixed space where interactions are equilibrating one another.

You then introduce a perturbation by moving a particle:

- state changes  
- information propagates through space  
- it is not instantaneous (think about a wave when stirring water)

Propagation speed:

$$
c \approx 3 \times 10^8 \text{ m/s}
$$

---

The behavior is interesting when repeated in a regular and predictable way:

making it oscillate in a controlled way around equilibrium:

$$
\psi(x,t) = A \cos(kx - \omega t)
$$

That allows studying how this perturbation interacts with nearby space and surfaces.

---

## Sentinel 2 physics

Scans a line, like a code bar:

- 10 m × 10 m pixels  
- on a ~290 km line  

detects on this line a row of reflection of sun beams.

---

Sun emits all wavelengths at once but at different intensity:

$$
E(\lambda)
$$

we have a light continuous spectrum (that’s why light is white)

---

13 different bands:

there is a split beam (like a prism that diffracts wavelength at different angles)

corresponding to 13 different short wavelength intervals where we retrieve how much light has been reflected.

Mathematically:

$$
L_b = \int_{\lambda_1}^{\lambda_2} L(\lambda)\, d\lambda
$$

---

We measure:

- incoming wavelength intensity from the sun  
- reflected one  

---

### Intensity

equals to the energy transmitted:

$$
E = h\nu
$$

energy proportional to number of photons captured:

$$
E \propto N_{\text{photons}}
$$

---

photon interacts (photoelectric effect) with electron on a silicon plate:

- electron is excited  
- charge is created  
- voltage appears  

$$
Q = I \cdot t
$$

this creates a polarity and hence tension in a circuit stored in a transistor  

we have a digitalized signal, ready to be sent to Earth  

---

the signal is sent to Earth for this line of pixels  

streaming to Earth after buffer (think Kafka), but at a very high rate to maintain the 10 m resolution (satellite moves at ~7.5 km/s):

$$
\Delta t \approx \frac{10}{7500} \approx 1.3 \text{ ms}
$$

---

metadata sent:

- position of satellite  
- time  
- velocity  

---

## Sentinel 1 physics

(from what I understood — keep that part)

it is actually the same antenna that shifts from emitting to receiving

---

emitting signal is about moving electrons, changing directions and accelerating them ⇒ breaking the current equilibrium  

accelerating charges generate electromagnetic waves.

---

we create a perturbation in the field:

a charged particle, when the wave reaches it:

- behaves differently  
- in an ordered controlled way  
- mimics our local movement (oscillation perpendicular to propagation)

---

the wave is aiming at creating a beam that is ~20–45° from the shortest path satellite → Earth:

- to avoid mirror reflection  
- to get stronger backscatter  
- to get more expressive geometry than just hitting the top of each pixel  

---

the antenna radiation is continuous over angles:

intensity distribution:

$$
I(\theta)
$$

we filter low intensity and keep a limited angular range around the main direction.

---

### Signal emission

$$
s(t) = A \cdot e^{i(2\pi f_0 t + \pi k t^2)}
$$

---

then the radar stops emitting and lets the signal propagate, and switches to reception mode.

---

the radar receives a signal back:

aggregation of all backscatter arriving at the same time:

$$
s_r(t) = \int A(\tau)\, e^{i\phi(\tau)} d\tau
$$

---

it knows from the signal signature (frequency, wavelength) that this is the right signal  

it compares to the emitted one:

- phase:

$$
\phi = \frac{4\pi R}{\lambda}
$$

- energy → amplitude  

---

we get a complex number encoding the signal:

$$
s = A e^{i\phi}
$$

---

surface bouncing can change the field direction:

we measure:

- vertical (VV)  
- horizontal (VH)  

---

the perturbation is periodic:

a charged particle oscillates and gains energy in that direction.

---

equivalent formulation:

$$
s(t) = \int \sigma(x)\, e^{i(2\pi f_0 t + \pi k t^2)} dx
$$

---

enough information to stream to Earth  

sends:

- complex number  
- time  
- position  
- velocity  

---

### Earth reconstruction

reconstruct position using:

Doppler effect:

$$
f_D = \frac{2v}{\lambda}
$$

(time-varying frequency due to motion)

---

time latency:

$$
R = \frac{c \Delta t}{2}
$$

(wave travels at speed of light)

---

bounce intensity measured per pixel (not yet cleaned data)

---

As the satellite moves:

the same ground point is observed multiple times from different positions  

→ signals have different phases  

→ aligning phases:

$$
\sum s_i \rightarrow \text{constructive interference}
$$

→ others cancel  

---

Synthesizing aperture:

mimics a longer antenna  

longer antenna ⇒ better resolution  

---

the radar switches back to emission mode