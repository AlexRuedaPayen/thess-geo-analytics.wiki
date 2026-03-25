# Sentinel 2 & 1

---

## Orbit

Two satellites, orbiting over the Earth at ~700–800 km above ground, non-stationary, making a full Earth orbit every ~100 minutes and sweeping all Earth through a swath every ~4–5 days at mid latitude.

Speed: ~7.5 km/s

$$
v \approx 7.5 \text{ km/s}
$$

Sun-synchronous, meaning it will always register at ~10:30 a.m. (local solar time for Sentinel-2 descending passes).

Can be:
- ascending (south → north)
- descending (north → south)

(The important point is constant local solar time for a given location.)

---

## Why 10:30?

- good sunlight  
- fewer shadows  
- stable reflectance  
- low cloud formation (more frequent in the afternoon, haze dissipation)  
- avoids pixel saturation for Sentinel 2  

---

## Constellation

The constellation’s platforms (satellites) follow the same route but are at different progress points.

---

## Wave

### Field

A field is:

a function describing how a quantity behaves at each point in space:

$$
F(x,y,z,t)
$$

---

### Two waves of interest

- light (both wave and particle, as shown by Young’s experiment)  
- electromagnetic wave (a perturbation of the electromagnetic field, which determines how a charged particle would move and what energy it would acquire)

$$
E = h\nu
$$

$$
c = \lambda \nu
$$

---

### Intuition

At a macroscopic level, a wave is a regular perturbation of the state of space.

Imagine a fixed space where interactions are equilibrating one another.

You introduce a perturbation by moving a particle:

- state changes  
- information propagates through space  
- not instantaneous  

$$
c \approx 3 \times 10^8 \text{ m/s}
$$

---

### Oscillation

When repeated in a regular and predictable way:

the perturbation oscillates around equilibrium:

$$
\psi(x,t) = A \cos(kx - \omega t)
$$

This allows studying:

- propagation  
- interaction with nearby space  
- interaction with surfaces  

---

## Sentinel 2 physics

### Acquisition

Scans a line, like a code bar:

- 10 m × 10 m pixels  
- ~290 km line  

Detects, on this line, a row of reflection of sun beams.

---

### Light

The Sun emits all wavelengths at once but at different intensities:

$$
E(\lambda)
$$

This forms a continuous spectrum (white light).

---

### Bands

13 different bands:

- light is split (like a prism)  
- each band corresponds to a short wavelength interval  
- we retrieve how much light has been reflected  

$$
L_b = \int_{\lambda_1}^{\lambda_2} L(\lambda)\, d\lambda
$$

---

### Measurement

We measure:

- incoming wavelength intensity  
- reflected intensity  

---

### Intensity

Equals the energy transmitted:

$$
E = h\nu
$$

Energy proportional to number of photons:

$$
E \propto N_{\text{photons}}
$$

---

### Detector

Photon interacts (photoelectric effect) with electron on a silicon plate:

- electron is excited  
- charge is created  
- voltage appears  

$$
Q = I \cdot t
$$

This creates a polarity and tension in a circuit stored in a transistor.

We obtain a digital signal, ready to be sent to Earth.

---

### Streaming

The signal is sent to Earth for this line of pixels.

Streaming after buffer (think Kafka), at a very high rate to maintain 10 m resolution (satellite moves at ~7.5 km/s):

$$
\Delta t \approx \frac{10}{7500} \approx 1.3 \text{ ms}
$$

---

### Metadata

- satellite position  
- velocity  
- time  

---

## Sentinel 1 physics

### Antenna

From what I understood:

it is the same antenna that shifts from emitting to receiving (hard underlying physics).

---

### Emission

Emitting signal is about moving electrons, changing direction and accelerating them ⇒ breaking equilibrium.

We call emitting a signal a **pulse** (a time window).

Each pulse is ideally independent:

(previous pulse returns should not interfere with the current one — in practice we filter overlaps mathematically)

---

### Wave creation

We create a perturbation in the field.

A charged particle, when reached by the wave:

- behaves differently  
- in an ordered, controlled way  
- oscillates perpendicular to propagation  

---

### Chirp

We use a frequency that varies linearly in time → a **chirp**.

$$
s(t) = A \cdot e^{i(2\pi f_0 t + \pi k t^2)}
$$

This allows:

- encoding time in frequency  
- identifying when the signal was emitted  
- obtaining a quadratic phase  

More bandwidth (higher frequency variation \(k\)):

→ higher time precision  

Longer signal:

→ more energy  

---

### Beam geometry

The wave creates a beam at ~20–45° from the vertical:

- stronger backscatter  
- better geometric description  

The antenna emits over a continuous angular cone:

$$
I(\theta)
$$

We filter low intensities and keep only a limited angular range around the main beam.

---

### Reception

The radar stops emitting, lets the signal propagate, then switches to reception mode.

The radar receives a signal:

aggregation of all backscatter:

$$
s_r(t) = \int A(\tau)\, e^{i\phi(\tau)} d\tau
$$

---

### Signal interpretation

From the signal:

- phase:

$$
\phi = \frac{4\pi R}{\lambda}
$$

- amplitude → energy  

We obtain a complex number:

$$
s = A e^{i\phi}
$$

---

### Polarization

Surface bouncing can change field direction.

We measure:

- vertical (VV)  
- horizontal (VH)  

---

### Equivalent formulation

$$
s(t) = \int \sigma(x)\, e^{i(2\pi f_0 t + \pi k t^2)} dx
$$

---

### Transmission

Enough information to stream to Earth:

- complex signal  
- time  
- position  
- velocity  

---

### Reconstruction

On Earth:

Doppler effect:

$$
f_D = \frac{2v}{\lambda}
$$

Time latency:

$$
R = \frac{c \Delta t}{2}
$$

Bounce intensity per pixel (not yet cleaned).

---

### SAR effect

As the satellite moves:

the same ground point is observed multiple times from different positions  

signals have different phases  

Aligning phases:

$$
\sum s_i \rightarrow \text{constructive interference}
$$

Others cancel.

---

### Synthetic aperture

Synthesizing aperture means mimicking a longer antenna.

Longer antenna ⇒ better resolution.

---

The radar switches back to emission mode.

---

## Transmitted packets

### Sentinel 2
