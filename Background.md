
Tiger-HLM is a distributed rainfall-runoff-streamflow model based on the original HLM concept developed by the Iowa Flood Center (IFC). In this framework, hydrologic processes are simulated by partitioning the landscape into **self-contained hydrologic response units** consisting of hillslopes connected to river channel links. This structure enables the formulation of a system of ordinary differential equations (ODEs) to represent water fluxes throughout the model.

Tiger-HLM Runoff model is designed for **large-scale, high-resolution simulations** using **GPU acceleration** and **distributed parallelism**. It focuses on **hillslope-scale processes**, where the landscape is divided into hillslopes (average area: **0.18 km²**) linked to river segments (average length: **0.47 km**) derived from **Hydrography 90 m**.

---

## Hillslope Model Structure

Each hillslope consists of **five connected storage components**:

1. **Snow Tank (H₀):**  
   - Accumulates precipitation as snow.  
   - Releases melt when temperature exceeds a threshold.

2. **Static Tank (H₁):**  
   - Represents shallow soil moisture.  
   - Regulates infiltration and evapotranspiration.  

3. **Surface Tank (H₂):**  
   - Stores excess water above infiltration capacity.  
   - Contributes directly to surface runoff.  

4. **Gravitational Tank (H₃):**  
   - Represents percolating water and lateral subsurface flow (interflow).  

5. **Aquifer Tank (H₄):**  
   - Models deep groundwater storage and baseflow contributions.  

---

## Model Diagram

The following figure illustrates the **hillslope storage structure** and **fluxes**:




---
## Governing Equations

The Tiger-HLM Runoff (`Runoff5`) model represents water movement through five interconnected storages 
(snow, static soil, surface water, gravitational water, and aquifer).  
The evolution of these storages is described by a system of **ordinary differential equations (ODEs):**

---

### 1. Snow Storage (H₀)

\[
\frac{dH_0}{dt} = P_s - M_s
\]

- **H₀** – Snow water equivalent (SWE)  
- **Pₛ** – Snow accumulation from precipitation (only when \(T < T_{\text{thr}}\))  
- **Mₛ** – Snowmelt released as liquid water (only when \(T > T_{\text{melt}}\))  

#### **Snow Tank Process Description**

The snow tank controls how precipitation is partitioned between snowfall and rainfall and how existing snowpack melts:  

- When **air temperature** \(T < T_{\text{thr}}\):  
  - All precipitation is stored as snow (\(P_s = P_r\))  
  - Melt does not occur unless \(T > T_{\text{melt}}\).  

- When **temperature exceeds the melt threshold** \(T_{\text{melt}}\):  
  - A portion of the snowpack melts:  
    \[
    M_s = \min(H_0, m_f \cdot T)
    \]
  - Meltwater is routed as input to the next storage.  

- When **\(T \geq T_{\text{thr}}\)**:  
  - Precipitation falls as rain (\(P_s = 0\)), and rainfall is directly routed downstream.  
  - If snowpack exists, meltwater is added to the rainfall flux:  
    \[
    x_1 = P_r + M_s
    \]
  - The snow storage decreases only by the amount of melt:
    \[
    \frac{dH_0}{dt} = -M_s
    \]

> **Code mapping:** The logic uses two thresholds (`temp_thr` for snow accumulation and `melt_thr` for snowmelt) to determine whether precipitation is stored as snow, melts partially, or is routed as rainfall. Meltwater (`M_s`) is constrained by the current snowpack \(H_0\) and flows to the static soil moisture storage.

---

### 2. Static Soil Moisture (H₁)

\[
\frac{dH_1}{dt} = (P_r + M_s) - R_{\text{ex}} - ET_s
\]

- **H₁** – Static soil water storage  
- **Pᵣ** – Rainfall input  
- **Rₑₓ** – Excess water overflow to surface when \(H_1 > H_u\) or ground is frozen  
- **ETₛ** – Actual evapotranspiration \(ET_s = \min(PET, H_1) \cdot f(s)\)  

> **Code mapping:** `dydt[STATE_STATIC] = d1 - out1`, where `d1` is water input and `out1` is evapotranspiration.

---

### 3. Surface Water Storage (H₂)

\[
\frac{dH_2}{dt} = R_{\text{ex}} - I_s - Q_s
\]

- **H₂** – Surface storage  
- **Iₛ** – Infiltration to gravitational storage (blocked if ground is frozen)  
- **Qₛ** – Overland flow, computed with Manning’s equation:

\[
Q_s = H_2 \cdot \min\Bigl(1, \alpha_2 \frac{L}{A_h} \cdot 60\Bigr)
\]

where:

\[
\alpha_2 = \frac{1}{n} H_2^{2/3} \sqrt{S}
\]

> **Code mapping:** `dydt[STATE_SURFACE] = d2 - out2`, with `out2` as surface runoff.

---

### 4. Gravitational Water Storage (H₃)

\[
\frac{dH_3}{dt} = I_s - I_g - Q_g
\]

- **H₃** – Gravitational (percolation) storage  
- **I_g** – Percolation to groundwater  
- **Q_g** – Interflow, parameterized as \(Q_g = H_3 / \alpha_3\)  

> **Code mapping:** `dydt[STATE_GRAV] = d3 - out3`.

---

### 5. Aquifer Storage (H₄)

\[
\frac{dH_4}{dt} = I_g - Q_b
\]

- **H₄** – Aquifer storage  
- **Q_b** – Baseflow, parameterized as \(Q_b = H_4 / \alpha_4\)  

> **Code mapping:** `dydt[STATE_AQUIFER] = d4 - out4`.

---

### 6. Total Runoff

The model computes two additional states for runoff outputs:

\[
Q_{\text{surf}} = Q_s
\]

\[
R_{\text{total}} = Q_s + Q_g + Q_b
\]

> **Code mapping:**  
> - `dydt[STATE_SURF_RUNOFF]` is driven by `out2` (surface runoff).  
> - `dydt[STATE_TOTAL_RUNOFF]` is the sum of surface, interflow, and baseflow divided by \(c_1\) (unit conversion).

---
## Numerical Implementation

Tiger-HLM Runoff is implemented as a GPU-accelerated hydrologic solver:

- Uses **adaptive Dormand–Prince RK45** for time integration.  
- Enforces **strict local error control** (\( rtol = 10^{-6} \), \( atol = 10^{-9} \)).  
- Supports **dynamic meteorological forcings** (temperature, precipitation).  
- Integrates with **MPI** for multi-node simulations and **OpenMP** for CPU-side computations.  

---

## Coupling with Tiger-HLM Routing

- The runoff output (\(R_{\text{total}}\)) from each hillslope is used as an input to the **Tiger-HLM Routing** module.  
- This enables simulation of **streamflow** across the entire river network.  
- Both modules can operate independently or in an integrated workflow.




