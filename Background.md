Tiger-HLM is a distributed rainfall-runoff-streamflow model based on the original HLM concept developed by the Iowa Flood Center (IFC).  

It builds upon the **HLM TETIS** framework, which decomposes hydrologic processes into interconnected storage components to better capture runoff generation mechanisms across diverse landscapes. In this framework, hydrologic processes are simulated by partitioning the landscape into **self-contained hydrologic response units**, where **each hillslope is directly linked to a corresponding river segment**. This structure enables the formulation of a system of ordinary differential equations (ODEs) to represent water fluxes throughout the network.

---

### Tiger-HLM Runoff Module

The **Tiger-HLM Runoff** module is a **physics-based, calibration-free hydrologic model** implemented in **C++** with **GPU acceleration**. It is designed as a **high-performance tool** for simulating runoff generation at the hillslope scale.  

It serves as the runoff generation component of the Tiger Hillslope Link Model (Tiger-HLM) framework, while streamflow routing is handled by the separate [**Tiger-HLM Routing**](https://github.com/PrincetonUniversity/Tiger_HLM_Routing) module.  
The runoff model can also be used **independently** to produce high-resolution runoff estimates.

---

### High-Resolution Domain Representation

The model is optimized for **large-scale simulations**, using high-resolution hillslopes (average area: **0.18 km²**) linked to river segments (average length: **0.47 km**) derived from the [**Hydrography 90 m**](https://hydrography.org/hydrography90m/hydrography90m_layers) dataset.  

---

## Model Diagram

The following figure illustrates the **hillslope storage components** and **fluxes**:

<p align="center">
  <img width="659" height="522" alt="Tiger-HLM_runoff_image" 
       src="https://github.com/user-attachments/assets/f9187ed7-91ec-4dbf-990d-a051b14aa04b" />
</p>


---
## Governing Equations

The Tiger-HLM Runoff (`Runoff5`) model represents water movement through five interconnected storages 
(snow, static soil, surface water, gravitational water, and aquifer).  
The evolution of these storages is described by a system of **ordinary differential equations (ODEs):**

---

### 1. Snow Storage (H₀)

$$
\frac{dH_0}{dt} = P_s - M_s
$$

- **H₀** – Snow water equivalent (SWE)  
- **$P_s$** – Snow accumulation from precipitation (only when $T < T_{\text{thr}}$)  
- **$M_s$** – Snowmelt released as liquid water (only when $T > T_{\text{melt}}$)  

#### Snow Tank Process Description

The snow tank controls how precipitation is partitioned between snowfall and rainfall and how existing snowpack melts:

- When **air temperature** $T < T_{\text{thr}}$:  
  - All precipitation is stored as snow ($P_s = P_r$).  
  - Melt does not occur unless $T > T_{\text{melt}}$.

- When **temperature exceeds the melt threshold** $T_{\text{melt}}$:  
  - A portion of the snowpack melts:
    $$
    M_s = \min(H_0, m_f \cdot T)
    $$
  - Meltwater is routed as input to the next storage.

- When **$T \geq T_{\text{thr}}$**:  
  - Precipitation falls as rain ($P_s = 0$), and rainfall is routed downstream.  
  - If snowpack exists, meltwater is added to rainfall:
    $$
    x_1 = P_r + M_s
    $$
  - Snow storage decreases only by melt:
    $$
    \frac{dH_0}{dt} = -M_s
    $$

> **Code mapping:** Two thresholds (`temp_thr` for snow accumulation and `melt_thr` for snowmelt) determine whether precipitation is stored as snow, melts partially, or is routed as rainfall. Meltwater $M_s$ is limited by available snowpack $H_0$ and flows to static soil moisture.

---

### 2. Static Soil Moisture (H₁)

$$
\frac{dH_1}{dt} = (P_r + M_s) - R_{\text{ex}} - ET_s
$$

- **H₁** – Static soil water storage  
- **Pᵣ** – Rainfall input  
- **Rₑₓ** – Excess water overflow to surface when $H_1 > H_u$ or ground is frozen  
- **ETₛ** – Actual evapotranspiration, $ET_s = \min(PET, H_1) 

> **Code mapping:** `dydt[STATE_STATIC] = d1 - out1`, where `d1` is water input and `out1` is evapotranspiration.

---

### PET Schemes

Two potential evapotranspiration (PET) formulations are implemented in `model_Runoff5.hpp`: **[Oudin](https://doi.org/10.1016/j.jhydrol.2004.08.026)** and **[Hamon](https://doi.org/10.1061/JYCEAJ.0000599)**. Only one is active at compile time.

**[Oudin PET](https://doi.org/10.1016/j.jhydrol.2004.08.026)** (currently active by default) estimates PET from extraterrestrial radiation (derived from latitude and day-of-year) and air temperature. It requires no additional meteorological inputs beyond temperature, making it well suited for large-domain runs where humidity/wind data aren't available. This is the default PET scheme in Tiger-HLM.

**[Hamon PET](https://doi.org/10.1061/JYCEAJ.0000599)** estimates PET from saturation vapor pressure and daylight fraction, also using only temperature and latitude as inputs, with different empirical assumptions than Oudin.

Both return PET in **m/min**, matching the units expected by the static soil moisture ODE ($ET_s = \min(PET, H_1)$ ).


---

### 3. Surface Water Storage (H₂)

$$
\frac{dH_2}{dt} = R_{\text{ex}} - I_s - Q_s
$$

- **H₂** – Surface storage  
- **Iₛ** – Infiltration to gravitational storage (blocked if ground is frozen)  
- **Qₛ** – Overland flow, computed with Manning’s equation:
  $$
  Q_s = H_2 \cdot \min\Bigl(1, \alpha_2 \frac{L}{A_h} \cdot 60\Bigr)
  $$

where:
$$
\alpha_2 = \frac{1}{n} H_2^{2/3} \sqrt{S}
$$

> **Code mapping:** `dydt[STATE_SURFACE] = d2 - out2`, with `out2` as surface runoff.

---

### 4. Gravitational Water Storage (H₃)

$$
\frac{dH_3}{dt} = I_s - I_g - Q_g
$$

- **H₃** – Gravitational (percolation) storage  
- **I_g** – Percolation to groundwater  
- **Q_g** – Interflow, $Q_g = H_3 / \alpha_3$  

> **Code mapping:** `dydt[STATE_GRAV] = d3 - out3`.

---

### 5. Aquifer Storage (H₄)

$$
\frac{dH_4}{dt} = I_g - Q_b
$$

- **H₄** – Aquifer storage  
- **Q_b** – Baseflow, $Q_b = H_4 / \alpha_4$  

> **Code mapping:** `dydt[STATE_AQUIFER] = d4 - out4`.

---

### 6. Total Runoff

The model computes two additional states for runoff outputs:

$$
Q_{\text{surf}} = Q_s
$$

$$
R_{\text{total}} = Q_s + Q_g + Q_b
$$

> **Code mapping:**  
> - `dydt[STATE_SURF_RUNOFF]` is driven by `out2` (surface runoff).  
> - `dydt[STATE_TOTAL_RUNOFF]` is the sum of surface, interflow, and baseflow divided by $c_1$ (unit conversion).

---
## Numerical Implementation

Tiger-HLM Runoff is implemented as a GPU-accelerated hydrologic solver:

- Uses **adaptive Dormand–Prince RK45** for time integration.  
- Enforces **strict local error control** (\( rtol = 10^{-6} \), \( atol = 10^{-9} \)).  
- Supports **dynamic meteorological forcings** (temperature, precipitation).  
- Integrates with **MPI** for multi-node simulations and **OpenMP** for CPU-side computations.  

---

## Coupling with Tiger-HLM Routing

- The runoff output ( \(R_{\text{total}}\) ) from each hillslope is used as an input to the **Tiger-HLM Routing** module.  
- This enables simulation of **streamflow** across the entire river network.  
- Both modules can operate independently or in an integrated workflow.




