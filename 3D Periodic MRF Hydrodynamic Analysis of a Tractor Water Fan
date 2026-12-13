# 3D Periodic MRF Hydrodynamic Analysis of a Tractor Marine Propeller / Water Fan (Ansys Fluent)

> **2-Line Summary:** Steady-state 3D incompressible RANS simulation of a single-blade periodic sector of a tractor water propeller/fan at $V_{\infty} = 30\text{ m/s}$ and $\omega = -523\text{ rad/s}$ ($\approx 4994\text{ RPM}$) using Ansys Fluent (Pressure-Based Coupled solver, SST $k$-$\omega$, MRF, and rotationally periodic boundaries) to evaluate per-blade thrust, torque, and hub/blade relative flow behavior.

---

## 1. Objective and Physical Context
* **Problem:** Evaluate the steady-state hydrodynamic performance (axial thrust, shaft torque, mass conservation, and relative velocity streamlines) of a preliminary tractor propeller/water fan design operating in liquid water at an axial inflow speed of $30\text{ m/s}$ and rotational speed of $523\text{ rad/s}$ around the $x$-axis.
* **Engineering Relevance:** Modeling a single angular blade passage with rotationally periodic boundaries and a Multiple Reference Frame (MRF) drastically reduces cell count and computational cost during preliminary propeller/impeller sizing while capturing 3D blade loading, hub-blade junction flow, and swirl generation.
* **Key Assumptions:**
  * Steady-state, 3D incompressible turbulent flow (single-phase `water-liquid`, no cavitation or free-surface modeling).
  * Rotational periodicity assumed across the circumferential sector faces (`side1`, `side1.1`, `side2`, `side2.1`), yielding per-passage (single-blade) integral forces and moments.
  * Moving Reference Frame (MRF) approximation applied to the inner rotating fluid zone (`mrf_region`) coupled with a stationary outer domain (`enclosure-enclosure_region1`).

---

## 2. Geometry, Domain, and Mesh
* **Geometry and Domain Setup:** Single-blade periodic sector consisting of a hub/nose cone and blade surface (`fan`) enclosed within a cylindrical/annular periodic passage split into an inner rotating zone (`mrf_region`, rotation axis origin at `(0.060065, 0, 0) m`, axis vector `(1, 0, 0)`) and a stationary outer enclosure (`enclosure-enclosure_region1`).
* **Discretization Strategy:** Polyhedral unstructured volume mesh generated for both the inner MRF zone and outer enclosure, with circumferential periodic interfaces matching the sector boundaries.
* **Mesh Quality:**
  * **Total mesh size:** `80,138` cells (`423,644` faces, `290,912` nodes)
    * `mrf_region`: `62,231` polyhedral cells — min orthogonal quality = `0.2134`, max aspect ratio = `33.15`
    * `enclosure-enclosure_region1`: `17,907` polyhedral cells — min orthogonal quality = `0.3999`, max aspect ratio = `9.94`
  * **Orthogonal quality distribution:** Over `80%` of cells fall within the `0.92–1.00` range, with no cells below `0.21`.

---

## 3. Numerical Setup and Boundary Conditions
| Parameter | Setting | Notes / Rationale |
| :--- | :--- | :--- |
| **Solver** | Pressure-Based, Steady, 3D, Double Precision (Ansys Fluent 2026 R1) | Double precision improves accuracy across periodic interfaces and rotating frames |
| **Turbulence Model** | SST $k$-$\omega$ | Captures boundary-layer development and adverse pressure gradients along twisted blades |
| **Fluid Material** | `water-liquid` ($\rho = 998.2\text{ kg/m}^3$, $\mu = 0.001003\text{ kg/(m}\cdot\text{s)}$) | Constant-property incompressible liquid water |
| **Cell Zone Conditions** | **`mrf_region`:** MRF active, $\omega = -523\text{ rad/s}$ about $x$-axis at $x_0 = 0.060065\text{ m}$<br>**`enclosure-enclosure_region1`:** Stationary fluid zone | Isolates rotational frame effects around the rotor while keeping farfield stationary |
| **Boundary Conditions** | **Inlet (`inlet`):** `velocity-inlet` = `30 m/s` (normal, absolute frame), $I = 5\%$, $\mu_t/\mu = 10$<br>**Outlet (`outlet`):** `pressure-outlet` = `0 Pa` (gauge), backflow $I = 5\%$, $\mu_t/\mu = 10$<br>**Blade & Hub (`fan`):** Moving wall (`0 rad/s` relative to adjacent MRF cell zone), `no-slip`<br>**Outer/Hub Walls (`wall`):** Stationary `no-slip` wall<br>**Sector Sides (`side1`, `side1.1`, `side2`, `side2.1`):** Rotationally periodic | Enforces zero relative velocity on the rotating blade and circumferential periodicity |
| **Discretization & Convergence** | Pressure-Velocity Coupling: `Coupled` (Pseudo Time Method: Global Time Step); Pressure: `Second Order`; Momentum, $k$, $\omega$: `Second Order Upwind`; Absolute Velocity Formulation; `786` iterations (`1e-3` absolute residual target) | Monitored residuals alongside `fan-trust`, `fan-moment`, and net `mass-flow-rate` |

---

## 4. Verification and Validation (V&V)
* **Iterative Convergence:** All scaled residuals converged below the `1e-3` criterion at iteration `786` (`continuity = 9.93e-4`, `x-velocity = 1.64e-6`, `y-velocity = 9.59e-7`, `z-velocity = 1.41e-6`, `k = 3.69e-5`, `omega = 1.95e-5`).
* **Integral Monitor Stabilization & Mass Conservation:**
  * Net domain `mass-flow-rate` converged to `-3.9034e-05 kg/s` (effectively zero net mass imbalance across inlet/outlet).
  * `fan-trust` and `fan-moment` plateaued well before iteration `400` and remained steady through iteration `786`.
* **Grid Independence:** Single baseline polyhedral mesh (`80,138` cells) used for preliminary sizing; mesh refinement and near-wall prism-layer sensitivity are planned for the next design iteration.


---

## 5. Main Results and Discussion
* **Per-Sector Hydrodynamic Performance ($V_{\infty} = 30\text{ m/s}$, $\omega = -523\text{ rad/s}$):**
  | Metric (Single Periodic Sector) | Value | Notes |
  | :--- | :---: | :--- |
  | **Axial Thrust (`fan-trust`)** | `-1398.12 N` | Negative sign indicates tractor thrust pulling along $-x$ (upstream) |
  | **Shaft Torque (`fan-moment`)** | `18.11 N·m` | Torque about the $x$-axis per blade passage |
  | **Shaft Power ($P = |\omega \cdot M|$)** | `~9.47 kW` | Mechanical power absorbed per blade ($523\text{ rad/s} \times 18.11\text{ N·m}$) |
  | **Max Relative Velocity** | `67.8 m/s` | Observed near the outer blade span / tip region in the rotating frame |
  | **Net Mass Flow Imbalance** | `-3.90e-05 kg/s` | Confirms mass conservation across the periodic domain |

* **Flow Field & Pathline Observations:**
  * **Relative Velocity Vectors (`vector-1`):** Relative velocity magnitude ranges from `0.044 m/s` near stagnation/hub regions up to `67.8 m/s` along the outer blade section due to the combined axial inflow ($30\text{ m/s}$) and tangential blade speed ($\omega r$).
  * **3D Pathlines (`pathlines-1`):** Flow remains well-attached over the streamlined nose/hub cap and accelerates smoothly across the blade suction/pressure surfaces, imparting helical swirl into the downstream wake across the periodic boundaries.

---

## 6. Model Limitations
* **Limitations:**
  * **Preliminary Geometry & Mesh Resolution:** `80,138` cells without dedicated boundary-layer prism refinement is suitable for rapid preliminary force/torque trends, but $y^+$ resolution and tip-vortex capture require a finer grid.
  * **Single-Phase Assumption:** High relative velocities (`67.8 m/s`) in water can induce local static pressures below vapor pressure; cavitation is not modeled in this single-phase setup.
  * **Steady MRF Approximation:** Time-averaged MRF neglects unsteady blade-wake interactions, and `Reference Values` in Fluent remained at default air settings (`1.225 kg/m³`, `1 m²`), so dimensionless coefficients ($C_T, C_Q, \eta$) should be computed manually from water density and rotor diameter rather than read directly from default coefficient monitors.

---

## 7. Files in This Folder
* `README.md` — Case study documentation.
* `Ansys_Fluent_Water_Fan_Simulation_Report` — Exported Ansys Fluent simulation report and post-processing scenes/plots.
