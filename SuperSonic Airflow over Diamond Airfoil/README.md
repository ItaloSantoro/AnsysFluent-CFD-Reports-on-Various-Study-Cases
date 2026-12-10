# Supersonic Flow Over a Diamond-Shaped Airfoil (2D Ansys Fluent)

> **2-Line Summary:** Steady-state 2D supersonic flow simulation at $\text{Mach} = 2$ over a diamond-shaped airfoil using Ansys Fluent (Density-Based solver, ideal gas, Sutherland viscosity) with pressure-gradient grid adaption to capture shock waves and compare pressure drag and Mach number against shock-expansion theory.

---

## 1. Objective and Physical Context
* **Problem:** Analyze 2D supersonic flow ($\text{Mach} = 2$) around a diamond-shaped airfoil, capturing shock/expansion waves via grid adaption and evaluating static pressure, Mach number distributions, and pressure drag.
* **Engineering Relevance:** Supersonic airfoils and diamond-like cross sections are classical testbeds for compressible aerodynamics, wave drag, and shock-expansion theory before moving to complex high-speed configurations.
* **Key Assumptions:**
  * Steady-state 2D planar flow.
  * Air modeled as a compressible ideal gas with viscosity governed by Sutherland's law.
  * Grid adaption applied to improve resolution near shocks.

---

## 2. Geometry, Domain, and Mesh
* **Geometry and Reference Dimensions:** 2D diamond-shaped airfoil inside a surrounding fluid domain (`farfield` boundary). Reference values in the setup include a reference area of `1 m²` and reference length of `1 m`.
* **Discretization Strategy:** Structured/quadrilateral-style 2D, previously prepared in Ansys Discovery, mesh imported into Ansys Fluent, followed by field-variable cell-register grid adaption based on `gradient_of` `pressure` (`Static Pressure`).
* **Mesh Quality:**
  * Total cell count: `150000`
  * Minimum orthogonal quality / maximum aspect ratio: `8.56074e-02 / 6.72239e+03`

![Mesh and critical region close-up](images/mesh_overview.png)

---

## 3. Numerical Setup and Boundary Conditions
| Parameter | Setting | Notes / Rationale |
| :--- | :--- | :--- |
| **Solver** | Density-Based, Steady, 2D Planar | Suitable for compressible supersonic flows with shock waves |
| **Turbulence Model** | $k$-$\omega$ family| Second Order Upwind for turbulent kinetic energy & specific dissipation rate |
| **Thermal / Species Model** | Energy enabled; Density = `ideal-gas`; Viscosity = `Sutherland` | Captures compressibility and temperature-dependent viscosity |
| **Boundary Conditions** | **Airfoil:** `no-slip` wall<br>**Farfield:** `pressure-far-field` with Gauge Pressure = `50000 Pa`, Mach Number = `2`, Temperature = `150 K`, Turbulent Intensity = `1%`, Turbulent Viscosity Ratio = `2` | Supersonic farfield conditions matching problem specification |
| **Discretization & Convergence** | Second Order Upwind schemes; High Order Term Relaxation & Convergence Acceleration for Stretched Meshes enabled; Hybrid + FMG initialization (`fmg-initialization`) | Monitored scaled residuals during iteration run |

---

## 4. Verification and Validation (V&V)
* **Iterative Convergence:** Tracked scaled residuals across iterations (continuity, x/y-velocity, energy, turbulence equations).
<img width="873" height="468" alt="image" src="https://github.com/user-attachments/assets/c953fbdc-0452-4813-aa7f-c7c2709423ce" />


* **Grid Independence Study:**
  | Mesh | Cell Count | Pressure Drag | Vertex Avg. Mach (`(0.5, 0.3)` /`(1.0, 0.3)`)
  | :--- | :---: | :---: | :---: | :---: |
  | Initial (Pre-adaption) | `150000` | `1516.8973` | `1.8068219 / 2.157426` 
  | Adapted (`grad_pressure_2` / refined) | `168300` | `1517.6121 ` |` 1.8168418 / 2.177526` | `
* **Reference Comparison:** Compare vertex-averaged Mach number at `(0.5, 0.3)` -> `(1.0, 0.3)` and pressure drag against analytical shock-expansion theory (*Applications of Shock-Expansion Theory* course reference).

---

## 5. Main Results and Discussion
* **Flow Fields and Profiles:**
  * Static pressure and Mach number contours before and after grid adaption.
  * Pressure drag computed via the `Forces` report in the `Results` tab.

![Main flow field and wall distribution](images/results_summary.png)

* **Key Findings:**
  1. **Shock & Expansion Structure:** The leading-edge oblique shock compresses the freestream ($\text{Mach} = 2$, $p_{\text{gauge}} = 50000\text{ Pa}$) down to $\text{Mach} \approx 1.8168418$ on the forward wedge, before expanding across the shoulder to $\text{Mach} \approx 2.177526$ on the aft wedge.
  2. **Grid Adaption Sensitivity:** Applying pressure-gradient adaption (`150000` $\rightarrow$ `168300`) sharpens the shock transition along $y = 0.3$ and shifts the vertex-averaged Mach. (within `[5%]` of shock-expansion theory).
  3. **Pressure Drag Evaluation:** The integrated pressure drag changes from `1516.8973` N to `1517.6121` N after adaption.

---

## 6. Model Limitations
* **Limitations:** 2D steady formulation with specific turbulence and wall treatment assumptions;.
---

## 7. Files in This Folder
* `README.md` — Case study documentation.
* `report/` — Contours, line/point plots, residuals, and mesh adaption figures.
