## Sentinel 2 & 1 

two satellites, orbiting over the earth at ~700–800 km above ground, non-stationary, making a full earth orbit every ~100 minutes and sweeping all earth through a swath every ~4–5 days at mid latitude.

Speed : ~7.5 km/s

$$
v \approx 7.5 \text{ km/s}
$$

Sun-synchronous, will always register at ~10:30 a.m. (local solar time for Sentinel-2 descending passes)

Can be:
- ascending (south → north)
- descending (north → south)

(the key idea is constant local solar time for a given location)

---

### Why 10:30?

good sunlight  
fewer shadows  
stable reflectance  
low cloud formation (more frequent in the afternoon, haze dissipation)  
avoids pixel saturation for Sentinel 2  

---

constellation’s platform (satellites) follow the same route but are at different progress point  

---

## Wave

A field is:

a function that defines how something behaves at each point in space:

$$
F(x,y,z,t)
$$

---

Here we tackle interest in two waves:

light (light is both wave and particle, as by Young slot experiment)

electromagnetic (a perturbation of electromagnetic field, which determines how a charged particle would move and what energy it would acquire)

$$
E = h\nu
$$

$$
c = \lambda \nu
$$

---

At a macroscopic level, a wave is a regular perturbation of the state of space.

---

Imagine you have a fixed space where interactions are equilibrating one another.

You then introduce a perturbation by moving a particle:

state change but information propagate through space  
it is not instantaneous (think about a wave when stirring water)

$$
c \approx 3 \times 10^8 \text{ m/s}
$$

---

The behavior is interesting when repeated in a regular and predictable way this perturbation:

making it oscillate in a controlled way around the equilibrium

$$
\psi(x,t) = A \cos(kx - \omega t)
$$

That can allow to study how this perturbation interacts with the nearby space and how it interacts with surfaces.

---

## Sentinel 2 physics

Scans a line, like a code bar:

10m x 10m on a ~290 km line  

detect on this line a row of reflection of sun beams.

---

sun emits all wavelength at once but at different intensity:

$$
E(\lambda)
$$

we have a light continuous spectrum (that’s why light is white)

---

13 different bands:

there is a split beam (like a prism that diffracts wavelength at different angles)

corresponding to 13 different short wavelength intervals we focus on retrieving how much light has been reflected  

$$
L_b = \int_{\lambda_1}^{\lambda_2} L(\lambda)\, d\lambda
$$

---

We measure here:

- initial wavelength intensity from the sun  
- reflected one  

---

Intensity is measured like this:

equals to the energy transmitted:

$$
E = h\nu
$$

energy proportional to number of photons captured:

$$
E \propto N_{\text{photons}}
$$

---

photon interacts (photoelectric effect) with electron on a silicon plate  

this creates charge → polarity → voltage  

$$
Q = I \cdot t
$$

this creates a polarity and hence tension in a circuit stored in a transistor  

we have a digitalized signal, ready to be sent to earth  

---

the signal is sent to earth for this line of pixel  

streaming to earth after buffer (think Kafka) but at a very high rate to maintain the 10m resolution (the satellite moves at ~7.5 km/s):

$$
\Delta t \approx \frac{10}{7500} \approx 1.3 \text{ ms}
$$

---

metadata sent:

- position of satellite  
- velocity  
- time  

---

## Sentinel 1 physics

(from what I understood — keep that part)

it is actually the same antenna that shifts from emitting to receiving  

---

emitting signal is about moving electrons, changing directions and accelerating them ⇒ breaking the current equilibrium  

accelerating charges generate electromagnetic waves  

---

we create a perturbation in the field:

a charged particle will behave differently when the wave reaches it  

it mimics our local movement (a 2D movement perpendicular to propagation)

---

the wave is aiming at creating a beam that is ~20–45° to the shortest path satellite → earth:

- stronger backscatter  
- better geometry description than just hitting the top of each pixel  

---

the cone is a continuous angular distribution:

$$
I(\theta)
$$

highest intensity near main direction  

we filter low intensity and keep a limited angular range around the main beam  

---

### signal emission

$$
s(t) = A \cdot e^{i(2\pi f_0 t + \pi k t^2)}
$$

---

then the radar stops emitting signal and lets the signal propagate  

then it switches to reception mode  

---

the radar receives a signal back:

aggregation of all backscatter arriving at the same time  

$$
s_r(t) = \int A(\tau)\, e^{i\phi(\tau)} d\tau
$$

---

it knows from the signal signature (frequency, wavelength) that this is the right signal  

it compares to the emitted signal:

phase:

$$
\phi = \frac{4\pi R}{\lambda}
$$

energy → amplitude  

---

we get a complex number encoding the whole signal:

$$
s = A e^{i\phi}
$$

---

surface bouncing can change the field direction  

we measure:

- vertical (VV)  
- horizontal (VH)  

---

the perturbation is periodic:

a charged particle oscillates and gains energy in that direction  

---

equivalent formulation:

$$
s(t) = \int \sigma(x)\, e^{i(2\pi f_0 t + \pi k t^2)} dx
$$

---

enough information to stream to earth  

sends:

- complex number  
- time  
- position  
- velocity  

---

### Earth reconstruction

Doppler effect:

$$
f_D = \frac{2v}{\lambda}
$$

---

time latency:

$$
R = \frac{c \Delta t}{2}
$$

(wave propagates at speed of light)

---

bounce intensity measured for a pixel (not cleaned yet)

---

As the satellite moves:

the same ground point is observed multiple times from different positions  

signals have different phases  

by aligning phases:

$$
\sum s_i \rightarrow \text{constructive interference}
$$

others cancel  

---

Synthesizing aperture:

mimicking a longer antenna  

longer antenna ⇒ better resolution  

---

the radar switches back to emission mode  

---

## Transmitted packets

### Sentinel 2

`Packet {`

    `header {`
        `timestamp          // acquisition time (s)`
        `line_index         // row number`
        `tile_reference     // approximate geolocation`
    `}`

    `data {`
        `bands = {`
            `B2: [p₀, p₁, ..., p_M],`
            `B3: [p₀, p₁, ..., p_M],`
            `B4: [p₀, p₁, ..., p_M],`
            `B8: [p₀, p₁, ..., p_M],`
            `...`
        `}`
    `}`

    `metadata {`
        `satellite_position`
        `viewing_geometry`
        `calibration_params`
    `}`
`}`

we need that photon count is a reflectance proxy:

$$
\rho \propto N_{\text{photons}}
$$

We get thousands of lines per second (so that resolution is 10m at speed 7.5 km/s)

---

### Sentinel 1

`Packet {`

    `header {`
        `timestamp_tx`
        `timestamp_rx`
        `pulse_index`
        `swath_id`
        `polarization`
    `}`

    `data {`
        `samples[] = [`
            `(I₀, Q₀),`
            `(I₁, Q₁),`
            `...`
            `(I_N, Q_N)`
        `]`
    `}`

    `metadata {`
        `satellite_position`
        `satellite_velocity`
        `PRF`
        `sampling_rate`
        `radar_frequency`
    `}`
`}`

Complex signal:

$$
s = I + iQ
$$