# Sentinel-2 and Sentinel-1: Data Acquisition

---

## Orbit

Sentinel-2 and Sentinel-1 are satellites orbiting the Earth at about 700–800 km altitude.

They are not stationary (not geostationary).  
They complete one orbit in roughly:

$$
T \approx 100 \text{ minutes}
$$

Their speed is about:

$$
v \approx 7.5 \text{ km/s}
$$

They follow a **sun-synchronous orbit**.

This means they pass over a given location at nearly the same **local solar time** each time.

For Sentinel-2, this is around:

- ~10:30 a.m. for descending passes (north → south)

---

## Why 10:30?

This timing is a compromise:

- good sunlight (enough energy across wavelengths)
- limited shadows (better spatial readability)
- stable reflectance across acquisitions (important for time series)
- fewer clouds than later in the afternoon (convective clouds)
- avoids extreme illumination that could saturate some bands

---

## Constellation logic

Each satellite follows the same orbital path (same ground track),  
but they are at different positions along that orbit.

So:

- same trajectory
- different phase

This allows revisiting the same area more frequently:

- ~5 days (Sentinel-2 with 2 satellites)
- shorter at mid-latitudes

---

## Wave intuition

A wave is a **propagating perturbation of a system**.

Imagine a space with interactive forces. We'll call that a system.
A state is the system as considered as if it was in equilibrium. (We can see that as "its natural course without us

If you disturb it (move something), the effect propagates — not instantly.

If you repeat that perturbation regularly, you create a wave.

What matters is:

- how it propagates
- how it interacts with matter
- how it is modified by surfaces

---

## Electromagnetic waves

Light and radar are both electromagnetic waves.

They follow:

$$
c = \lambda \nu
$$

and:

$$
E = h \nu
$$

So:

- shorter wavelength → higher energy
- wavelength determines interaction with matter

---

## Two types of waves in EO

We use two different regimes:

### Sentinel-2
- passive
- measures **reflected sunlight**

### Sentinel-1
- active
- emits a wave and measures the response

So conceptually:

- Sentinel-2 → "what comes back from the Sun"
- Sentinel-1 → "how the system reacts when we excite it"

---

## Sentinel-2 physics

### Acquisition (intuitive)

Sentinel-2 scans the Earth line by line.

Think of it as building the image progressively while moving forward.

At 10 m resolution:

$$
1 \text{ pixel} = 10 \times 10 = 100 \text{ m}^2
$$

Across a swath of about:

$$
\sim 290 \text{ km}
$$

So at each instant, a full line (~290 km wide) is acquired.

---

### Light and spectrum

The Sun emits a continuous spectrum (white light).

Sentinel-2 does **not** measure everything continuously.

Instead:

- it splits light into **13 bands**
- each band = a small wavelength interval

Conceptually similar to a prism separating light.

---

### What is measured

Each band measures intensity:

$$
\text{Intensity} \propto N_{\text{photons}}
$$

More photons → more energy detected.

---

### From photons to signal

- photons hit a silicon detector
- electrons are excited (photoelectric effect)
- charge accumulates
- converted into voltage
- digitized into a signal

So each pixel = a digital value per band.

---

### Reflectance (core idea)

We are not interested in raw energy.

We want how much the surface reflects:

$$
\rho = \frac{\text{reflected energy}}{\text{incoming energy}}
$$

This normalizes illumination and allows comparison across time.

---

## Sentinel-1 physics

Sentinel-1 is fundamentally different.

It is an **active sensor**:

- emits a microwave signal
- interacts with the surface
- measures the returned signal

---

### What is measured

The quantity is backscatter:

$$
\sigma^0 \propto \text{returned energy}
$$

---

### What controls the signal

- surface roughness
- geometry (angle, orientation)
- dielectric properties (especially water content)

---

### Key properties

- works at night
- penetrates clouds
- sensitive to structure and moisture

---

## Final intuition

- Sentinel-2 → measures **biochemical response** (light absorption/reflection)
- Sentinel-1 → measures **structural + moisture response**

So:

- optical = interaction with light
- radar = interaction with emitted wave

Together they describe the same field from two different physical perspectives.