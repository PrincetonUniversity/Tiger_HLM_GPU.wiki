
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

The Tiger-HLM Runoff (`Runoff5`) model represents water movement through five interconnected storages (snow, static soil, surface water, gravitational water, and aquifer). The evolution of these storages is described by a system of **ordinary differential equations (ODEs)**:


### 1. Snow Storage (H₀)

$$
\frac{dH_0}{dt} = P_s - M_s
$$

* $H_0$: Snow storage
* $P_s$: Snow accumulation (precipitation stored as snow when $T < T_{thr}$)
* $M_s$: Snowmelt (temperature-dependent, $M_s = \min(H_0, m_f \cdot T)$)

---

### 2. Static Soil Moisture (H₁)

$$
\frac{dH_1}{dt} = (P_r + M_s) - R_{ex} - ET_s
$$

* $H_1$: Static soil water storage
* $P_r$: Rainfall input
* $R_{ex}$: Excess water overflow to surface when $H_1 > H_u$ or ground is frozen
* $ET_s$: Actual evapotranspiration computed as $ET_s = \min(PET, H_1) \cdot f(s)$

> In the code: `dydt[STATE_STATIC] = d1 - out1`, where `d1` is water input and `out1` is evapotranspiration.

---

### 3. Surface Water Storage (H₂)

$$
\frac{dH_2}{dt} = R_{ex} - I_s - Q_s
$$

* $H_2$: Surface storage
* $I_s$: Infiltration to gravitational storage (blocked if ground is frozen)
* $Q_s$: Overland flow, computed using Manning’s equation:

$$
Q_s = H_2 \cdot \min\Bigl(1, \alpha_2 \frac{L}{A_h} \cdot 60\Bigr)
$$

where $\alpha_2 = \frac{1}{n} H_2^{2/3} \sqrt{S}$.

> In the code: `dydt[STATE_SURFACE] = d2 - out2`, with `out2` as surface runoff.

---

### 4. Gravitational Water Storage (H₃)

$$
\frac{dH_3}{dt} = I_s - I_g - Q_g
$$

* $H_3$: Gravitational (percolation) storage
* $I_g$: Percolation to groundwater
* $Q_g$: Interflow, parameterized as $Q_g = H_3 / \alpha_3$

> In the code: `dydt[STATE_GRAV] = d3 - out3`.

---

### 5. Aquifer Storage (H₄)

$$
\frac{dH_4}{dt} = I_g - Q_b
$$

* $H_4$: Aquifer storage
* $Q_b$: Baseflow, parameterized as $Q_b = H_4 / \alpha_4$

> In the code: `dydt[STATE_AQUIFER] = d4 - out4`.

---

### 6. Total Runoff

The model computes two additional states for runoff outputs:

$$
Q_{surf} = Q_s
$$

$$
R_{total} = Q_s + Q_g + Q_b
$$

> In the code:
>
> * `dydt[STATE_SURF_RUNOFF]` is driven by `out2` (surface runoff).
> * `dydt[STATE_TOTAL_RUNOFF]` is the sum of surface, interflow, and baseflow divided by $c_1$ (unit conversion).


---
## Governing Equations

The water balance for each storage is formulated as a system of **ordinary differential equations (ODEs):**

\[
\frac{dH_0}{dt} = X_0 - Y_0
\]
- \( H_0 \) – Snow storage  
- \( X_0 \) – Snow accumulation (precipitation as snow)  
- \( Y_0 \) – Snowmelt  

---

\[
\frac{dH_1}{dt} = X_1 + Y_0(H_0) - X_2 - Y_1 - I_2
\]
- \( H_1 \) – Static soil moisture  
- \( X_1 \) – Rainfall input to soil  
- \( X_2 \) – Excess runoff  
- \( Y_1 \) – Evapotranspiration  
- \( I_2 \) – Infiltration to gravitational storage  

---

\[
\frac{dH_2}{dt} = X_2(H_1) - Y_2
\]
- \( H_2 \) – Surface water storage  
- \( Y_2 \) – Overland flow (surface runoff)  

---

\[
\frac{dH_3}{dt} = I_2(H_1) - I_3 - Y_3
\]
- \( H_3 \) – Gravitational water  
- \( I_3 \) – Percolation to aquifer  
- \( Y_3 \) – Lateral subsurface runoff (interflow)  

---

\[
\frac{dH_4}{dt} = I_3(H_3) - Y_4
\]
- \( H_4 \) – Aquifer storage  
- \( Y_4 \) – Groundwater discharge (baseflow)  

---

### Total Runoff

The **total runoff** exported from each hillslope is:

\[
R_{\text{total}} = Y_2 + Y_3 + Y_4
\]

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




