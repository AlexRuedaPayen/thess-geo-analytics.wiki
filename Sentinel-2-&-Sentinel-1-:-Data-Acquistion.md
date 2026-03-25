# Sentinel-2 and Sentinel-1: Data Acquisition

---

## Orbit

Sentinel-2 and Sentinel-1 are satellites orbiting the Earth at about 700–800 km altitude.

They are non-stationary (not geostationary), making a full orbit in roughly:

$$
T \approx 100 \text{ minutes}
$$

Their speed is about:

$$
v \approx 7.5 \text{ km/s}
$$

We can relate orbital motion (simplified circular orbit):

$$
v = \sqrt{\frac{GM}{R}}
$$

where:
- \(G\) is the gravitational constant  
- \(M\) is Earth’s mass  
- \(R\) is orbital radius  

---

They follow a **sun-synchronous orbit**.

This means the orbital plane precesses such that the satellite crosses a given location at constant solar time.

This comes from balancing Earth oblateness (J2 perturbation):

$$
\dot{\Omega} \propto \frac{J_2 R_E^2}{a^2 (1 - e^2)^2}
$$

---

For Sentinel-2:
- ~10:30 a.m. (descending pass)

---

## Why 10:30?

- good sunlight → high signal-to-noise ratio  
- fewer shadows → better spatial interpretation  
- stable reflectance → comparable time series  

Radiance depends on illumination:

$$
L \propto E_{\text{sun}} \cdot \cos(\theta)
$$

---

## Constellation

Satellites follow the same orbit but are phase-shifted.

Revisit time:

$$
T_{\text{revisit}} = \frac{T_{\text{orbit}}}{N_{\text{sat}}}
$$

(approximate intuition)

---

## Wave

A field defines how something behaves in space.

A wave is a **propagating perturbation** of that field.

Mathematically, a wave satisfies:

$$
\frac{\partial^2 \psi}{\partial t^2} = c^2 \nabla^2 \psi
$$

---

### Electromagnetic waves

$$
c = \lambda \nu
$$

$$
E = h \nu = \frac{hc}{\lambda}
$$

Electric field form:

$$
E(x,t) = E_0 \cos(kx - \omega t)
$$

---

## Sentinel-2 physics

### Acquisition

Pushbroom acquisition:

$$
\text{pixel area} = 10 \times 10 = 100 \text{ m}^2
$$

Swath:

$$
\sim 290 \text{ km}
$$

Ground sampling distance (GSD):

$$
\text{GSD} = \frac{H \cdot p}{f}
$$

where:
- \(H\) = altitude  
- \(p\) = detector size  
- \(f\) = focal length  

---

### Radiometry

Incoming solar irradiance:

$$
E_{\lambda}^{\text{sun}}
$$

Measured radiance:

$$
L_{\lambda}
$$

Reflectance:

$$
\rho_{\lambda} = \frac{\pi L_{\lambda}}{E_{\lambda}^{\text{sun}} \cos(\theta_s)}
$$

---

### Photon model

Energy per photon:

$$
E = h \nu
$$

Number of photons:

$$
N = \frac{E_{\text{total}}}{h \nu}
$$

Signal:

$$
S \propto N
$$

---

### Detector physics

Photocurrent:

$$
I \propto \Phi
$$

where \( \Phi \) = photon flux.

Charge accumulation:

$$
Q = I \cdot t
$$

---

### Spectral bands

Each band integrates over wavelength:

$$
L_b = \int_{\lambda_1}^{\lambda_2} L(\lambda) R_b(\lambda)\, d\lambda
$$

---

## Sentinel-1 physics

### Emission

Radar emits a chirp signal:

$$
s(t) = A \cdot e^{i(2\pi f_0 t + \pi k t^2)}
$$

---

### Wave propagation

Travel time:

$$
R = \frac{c \cdot \Delta t}{2}
$$

(two-way travel)

---

### Doppler effect

Frequency shift:

$$
f_D = \frac{2v}{\lambda}
$$

This allows azimuth resolution.

---

### Backscatter

Measured quantity:

$$
\sigma^0 = \frac{P_r}{P_i}
$$

where:
- \(P_r\) = received power  
- \(P_i\) = incident power  

Radar equation:

$$
P_r = \frac{P_t G^2 \lambda^2 \sigma}{(4\pi)^3 R^4}
$$

---

### Complex signal

Received signal:

$$
s = A e^{i\phi}
$$

- amplitude \(A\) → intensity  
- phase \( \phi \) → geometry  

---

### Interference

Phase difference:

$$
\Delta \phi = \frac{4\pi \Delta R}{\lambda}
$$

---

### Polarization

We measure:

- VV  
- VH  

Field vector:

$$
\vec{E} = (E_V, E_H)
$$

---

## Reconstruction

Distance:

$$
R = \frac{c \cdot t}{2}
$$

Velocity effect:

$$
f_D \sim \frac{v}{\lambda}
$$

Resolution:

$$
\delta R = \frac{c}{2B}
$$

---

## Final intuition

Sentinel-2:

$$
\text{measure } L_{\lambda} \rightarrow \rho_{\lambda}
$$

Sentinel-1:

$$
\text{emit } s(t) \rightarrow \text{measure } \sigma^0
$$

---

Two complementary physics:

- optical → interaction with sunlight  
- radar → interaction with emitted wave  

Same field, two different probes.