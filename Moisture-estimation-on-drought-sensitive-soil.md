<h1>Soil Moisture Inference from Sentinel-1 and Sentinel-2</h1>

<h2>1. Problem Framing</h2>

<p>
We aim to infer <b>soil moisture dynamics</b> from satellite observations by combining:
</p>

<ul>
<li>Radar backscatter from <b>Sentinel-1</b></li>
<li>Vegetation indices (NDVI) from <b>Sentinel-2</b></li>
</ul>

<p>
We focus on estimating a <b>relative soil moisture signal</b>, rather than absolute volumetric water content.
</p>

<p>
Let:
</p>

$$
m_t \in [0,1]
$$

<p>
denote the relative soil moisture at time <b>t</b>.
</p>

<p>
We start with a temporal formulation over a single AOI (Area of Interest):
</p>

$$
m_t \quad \text{or more generally} \quad m(x,t)
$$

---

<h2>2. Observations</h2>

<p>
At each time step, we observe:
</p>

$$
y_t = (y_t^{(1)}, y_t^{(2)})
$$

<p>with:</p>

$$
y_t^{(1)} = VV_t \quad \text{(Sentinel-1 radar backscatter)}
$$

$$
y_t^{(2)} = NDVI_t \quad \text{(Sentinel-2 vegetation index)}
$$

---

<h2>3. Hidden-State Formulation</h2>

<p>
The key idea is:
</p>

<ul>
<li>$m_t$ is <b>hidden</b></li>
<li>$y_t$ is <b>observed</b></li>
<li>observations are <b>indirect and noisy</b></li>
</ul>

<p>
We define an observation model:
</p>

$$
VV_t = f(m_t, NDVI_t, \theta_t) + \epsilon_t
$$

<p>where:</p>

<ul>
<li>$f$ is a forward model</li>
<li>$\theta_t$ are nuisance variables (geometry, angle, etc.)</li>
<li>$\epsilon_t$ is noise</li>
</ul>

<p>
For a first model, we simplify:
</p>

$$
VV_t = f(m_t, NDVI_t) + \epsilon_t
$$

---

<h2>4. Minimal Forward Model</h2>

<p>A simple linear approximation:</p>

$$
VV_t = a m_t + b \, NDVI_t + c + \epsilon_t
$$

<p>
Interpretation:
</p>

<ul>
<li>Radar backscatter depends on soil moisture</li>
<li>It also depends on vegetation</li>
</ul>

<p>A slightly richer model:</p>

$$
VV_t = a m_t + b NDVI_t + c \, m_t NDVI_t + d + \epsilon_t
$$

---

<h2>5. Temporal Dynamics</h2>

<p>
Soil moisture is not independent in time.
</p>

<p>
We introduce a latent dynamic model:
</p>

$$
m_t = g(m_{t-1}, u_t) + \xi_t
$$

$$
VV_t = f(m_t, NDVI_t) + \epsilon_t
$$

<p>
In a minimal version:
</p>

$$
m_t \approx m_{t-1} + \epsilon_t
$$

<p>
This encodes that moisture evolves smoothly over time.
</p>

---

<h2>6. Inverse Problem</h2>

<p>
We aim to recover the latent trajectory:
</p>

$$
(m_1, \dots, m_T)
$$

<p>
from observations:
</p>

$$
(VV_t, NDVI_t)_{t=1}^T
$$

---

<h2>7. Variational Formulation</h2>

<p>
We solve:
</p>

$$
\min_{m_1,\dots,m_T}
\sum_{t=1}^T (VV_t - f(m_t, NDVI_t))^2
+ \lambda \sum_{t=2}^T (m_t - m_{t-1})^2
$$

<p>subject to:</p>

$$
0 \le m_t \le 1
$$

<p>
Interpretation:
</p>

<ul>
<li>First term: data fidelity</li>
<li>Second term: temporal smoothness</li>
<li>Constraint: physical plausibility</li>
</ul>

---

<h2>8. Why the Problem is Ill-Posed</h2>

<p>
Multiple values of $m_t$ can explain the same observation:
</p>

$$
VV_t = a m_t + b NDVI_t + c
$$

<p>
Temporal regularization is essential to obtain meaningful solutions.
</p>

---

<h2>9. Model Extensions</h2>

<h3>Interaction Model</h3>

$$
VV_t = a m_t + b NDVI_t + c \, m_t NDVI_t + d + \epsilon_t
$$

<p>
Vegetation modulates sensitivity to moisture.
</p>

---

<h3>Dual Polarization (Optional)</h3>

$$
VV_t = f(m_t, NDVI_t) + \epsilon_t
$$

$$
VH_t = g(NDVI_t) + \eta_t
$$

<p>
VH can act as an additional vegetation constraint.
</p>

---

<h2>10. AOI Design</h2>

<p>We consider three types of AOIs:</p>

<ul>
<li><b>Irrigated agriculture</b></li>
<li><b>Rainfed agriculture</b></li>
<li><b>Dry shrubland</b></li>
</ul>

<p>Recommended size:</p>

$$
500m \times 500m \quad \text{to} \quad 1.5km \times 1.5km
$$

<p>
This ensures:
</p>

<ul>
<li>noise reduction</li>
<li>land-cover homogeneity</li>
<li>interpretability</li>
</ul>

---

<h2>11. Spatial Extension (Optional)</h2>

<p>
We can extend to:
</p>

$$
m(x,t) \quad \text{or} \quad m_{i,t}
$$

<p>
with spatial regularization:
</p>

$$
\lambda_S \sum_{(i,j)} (m_{i,t} - m_{j,t})^2
$$

<p>
But this is optional for the first version.
</p>

---

<h2>12. Key Insight</h2>

<p>
We do not aim to retrieve exact soil moisture.
</p>

<p>
Instead, we estimate a:
</p>

<p><b>stable, interpretable relative moisture signal</b></p>

<p>
that can support:
</p>

<ul>
<li>drought monitoring</li>
<li>agricultural analysis</li>
<li>water management</li>
</ul>