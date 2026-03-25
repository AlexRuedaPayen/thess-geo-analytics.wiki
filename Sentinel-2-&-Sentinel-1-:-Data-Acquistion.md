## Sentinel 2 & 1 

Two satellites, orbiting over the Earth at ~700–800 km above ground, non-stationary, making a full Earth orbit every ~100 minutes and sweeping all Earth through a swath every ~4–5 days at mid latitude.

Speed: ~7.5 km/s

$$
v \approx 7.5 \text{ km/s}
$$

Sun-synchronous, meaning it will always register at ~10:30 a.m. (local solar time for Sentinel-2 descending passes).

Can be:
- ascending (south → north)
- descending (north → south)

(the important point is: same local solar time at a given location, not specifically at poles)

---

### Why 10:30?

- good sunlight  
- fewer shadows  
- stable reflectance  
- lower cloud formation (more frequent in the afternoon, haze dissipation)  
- avoids pixel saturation for Sentinel 2  

---

Constellation’s platform (satellites) follow the same route but are at different progress points.

---

## Wave

A field is:

a function that defines how something behaves at each point in space:

$$
F(x, y, z, t)
$$

---

Here we tackle interest in two waves:

- light (both wave and particle, as shown by Young’s experiment)
- electromagnetic wave (a perturbation of the electromagnetic field, which determines how a charged particle would move and what energy it would acquire)

Force on a charge:

$$
\vec{F} = q \vec{E}
$$

---

At a macroscopic level, a wave is a regular perturbation of the state of space.

---

Imagine you have a fixed space where interactions are equilibrating one another.

You introduce a perturbation by moving a particle:

- state changes  
- information propagates through space  
- not instantaneous  

Propagation speed:

$$
c \approx 3 \times 10^8 \text{ m/s}
$$

(think of a wave when stirring water)

---

The behavior is interesting when repeated in a regular and predictable way:

→ oscillation around equilibrium

$$
\psi(x,t) = A \cos(kx - \omega t)
$$

This allows studying:

- propagation  
- interaction with nearby space  
- interaction with surfaces  

---

## Sentinel 2 physics

Scans a line, like a code bar:

- 10 m × 10 m pixels  
- over a ~290 km line  

detects on this line a row of reflection of sun beams.

---

Sun emits all wavelengths at once but at different intensity:

$$
E(\lambda)
$$

we have a continuous spectrum (that’s why light is white)

---

13 different bands:

there is a split beam (like a prism that diffracts wavelength at different angles)

corresponding to 13 different short wavelength intervals where we focus on retrieving how much light has been reflected.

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
E = h \nu
$$

equivalent (since speed of light is fixed):

$$
c = \lambda \nu
$$

energy proportional to number of photons captured:

$$
E \propto N_{\text{photons}}
$$

---

### Detector

photon interacts (photoelectric effect) with electrons on a silicon plate:

- electron is excited  
- creates charge  
- creates voltage  

$$
Q = I \cdot t
$$

this creates a polarity and hence tension in a circuit that is stored in a transistor  

we have a digitalized signal, ready to be sent to Earth  

---

The signal is sent to Earth for this line of pixels.

Streaming to Earth after buffer (think Kafka), but at a very high rate to maintain the 10 m resolution (satellite moves at ~7 km/s):

$$
\Delta t \approx \frac{10}{7500} \approx 1.3 \text{ ms}
$$

---

Metadata sent:

- position of satellite  
- time  
- velocity  

---

## Sentinel 1 physics

For the sake of the problem let’s separate the antenna into two:

- one that emits signal  
- one that receives signal  

(in reality it is the same antenna switching between emission and reception)

---

### Emission

emitting signal is about moving electrons, changing direction and accelerating them → breaking equilibrium  

accelerating charges generate electromagnetic waves.

---

We create a perturbation in the field:

a charged particle, when reached by the wave:

- behaves differently  
- oscillates in a controlled way  
- motion is perpendicular to propagation  

---

The wave is aiming at creating a beam that is ~20–40° from vertical:

→ avoids mirror reflection  
→ improves interaction with surface structure  

---

### Emitted signal

$$
s(t) = A \cdot e^{i(2\pi f_0 t + \pi k t^2)}
$$

---

### Reception

the radar receives a signal back:

aggregation of all backscatter arriving at the same time:

$$
s_r(t) = \int A(\tau) e^{i\phi(\tau)} d\tau
$$

---

it knows from the signal signature (frequency, wavelength) that this is the emitted signal  

it compares to the emitted one:

- phase → geometry  

$$
\phi = \frac{4\pi R}{\lambda}
$$

- energy → amplitude  

$$
A \propto \sqrt{P_r}
$$

---

we get a complex number encoding the signal:

$$
s = A e^{i\phi}
$$

---

surface bouncing can change the field direction:

we measure:

- vertical polarization (VV)  
- horizontal polarization (VH)  

field:

$$
\vec{E} = (E_V, E_H)
$$

---

the perturbation is periodic:

a charged particle oscillates and gains energy in that direction.

---

Equivalent (received signal formulation):

$$
s(t) = \int \sigma(x) e^{i(2\pi f_0 t + \pi k t^2)} dx
$$

---

enough information to stream to Earth.

sends:

- complex signal  
- time  
- position  
- velocity  

---

### Reconstruction (on Earth)

position reconstructed using:

- Doppler effect:

$$
f_D = \frac{2v}{\lambda}
$$

(motion shifts frequency)

- time latency:

$$
R = \frac{c \cdot \Delta t}{2}
$$

(wave travels at speed of light)

- intensity of returned signal  

(pixel value before full processing)

---