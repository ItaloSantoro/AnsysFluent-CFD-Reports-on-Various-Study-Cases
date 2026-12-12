# 3D Aerodynamic Analysis of a Two-Element Formula Rear Wing (Ansys Fluent)

> **2-Line Summary:** Steady-state 3D incompressible RANS simulation of a generic two-element formula race car rear wing at $V_{\infty} = 40\text{ m/s}$ using Ansys Fluent (Pressure-Based Coupled solver, SST $k$-$\omega$, polyhedral mesh with 5 prism layers) to evaluate downforce, drag, element-wise $C_l$/$C_d$, and wake recirculation zones.

---

## 1. Objective and Physical Context
* **Problem:** Analyze the 3D external aerodynamics of a generic two-element formula-style rear wing inside a virtual wind tunnel at an inlet velocity of $40\text{ m/s}$ (Case 2 operating point), evaluating total downforce and drag, individual wing aerodynamic coefficients ($C_l, C_d$), maximum flow velocity, and wake recirculation regions.
* **Engineering Relevance:** Multi-element rear wings generate a substantial share of downforce in open-wheel motorsport; predicting slot-gap flow interaction, endplate effects, and boundary-layer separation is critical for balancing downforce against aerodynamic drag.
* **Key Assumptions:**
  * Steady-state, 3D incompressible turbulent flow (no gravity).
  * Air modeled with default constant properties in Ansys Fluent ($\rho = 1.225\text{ kg/m}^3$, $\mu = 1.7894 \times 10^{-5}\text{ kg/(m}\cdot\text{s)}$).
  * Virtual wind tunnel outer walls modeled as symmetry planes to minimize blockage/wall-shear interference.

---

## 2. Geometry, Domain, and Mesh
* **Geometry and Reference Dimensions:** Generic two-element rear wing (main/bottom plane + upper flap/top wing + vertical endplate supports) enclosed in a rectangular virtual wind tunnel:
  * **Top wing chord:** `188 mm`
  * **Bottom wing chord:** `242 mm`
  * **Span (width, both wings):** `960 mm`
  * **Reference values used for $C_l, C_d$:** Area: `0.4128 m^2` Lenght:`0.43 m`
* **Discretization Strategy:** Generated via the **Ansys Fluent Meshing Watertight Geometry Workflow**, featuring a polyhedral volume mesh with **5 boundary-layer prism layers** along the wing surfaces and vertical supports.
* **Mesh Quality:**
  * Total cell count: `~300,000` cells
  * Minimum orthogonal quality: `2.01089e-01`
  * Maximum Aspect Ratio: `2.95514e+01`


---

## 3. Numerical Setup and Boundary Conditions
| Parameter | Setting | Notes / Rationale |
| :--- | :--- | :--- |
| **Solver** | Pressure-Based, Steady, 3D (No gravity) | Standard formulation for low-Mach external incompressible aerodynamics |
| **Turbulence Model** | SST $k$-$\omega$ | Well-suited for adverse pressure gradients and flow separation on multi-element airfoils |
| **Fluid Material** | Default `air` (constant density & viscosity) | Incompressible regime ($M \approx 0.12$ at $40\text{ m/s}$) |
| **Boundary Conditions** | **Inlet:** `velocity-inlet` = `40 m/s` (Case 2)<br>**Outlet:** `pressure-outlet` = `0 Pa` (gauge)<br>**Tunnel walls (all except inlet/outlet):** `symmetry`<br>**Top wing, bottom wing & vertical supports:** `no-slip` wall | Reproduces Case 2 free-stream wind tunnel conditions |
| **Discretization & Convergence** | Pressure-Velocity Coupling: `Coupled`; Pseudo Time Method: `Global Time Step`; Spatial discretization: `Second Order`; Hybrid initialization; `600` iterations (`1e-6` residual target for continuity & momentum) | Coupled solver accelerates convergence on polyhedral meshes |

---

## 4. Verification and Validation (V&V)
* **Iterative Convergence:** Monitored scaled residuals (`1e-6` convergence criterion for continuity and momentum) along with force monitors across 600 iterations.
* **Reference / Sanity Checks:** Verified force directions (negative Y-force corresponding to downforce, positive X-force corresponding to drag), maximum domain velocity above free-stream ($> 40\text{ m/s}$ in suction peaks), and physical symmetry across the mid-span plane.

---

## 5. Main Results and Discussion
* **Aerodynamic Forces & Coefficients ( $V_{\infty} = 40\text{ m/s}$):**
  | Component | Downforce (N) | Drag Force (N) | $C_l$ | $C_d$ |
  | :--- | :---: | :---: | :---: | :---: |
  | **Top Wing** | `-141.92` | `149.57` | ` -0.8` | ` 0.7` |
  | **Bottom Wing** | `-348.18` | `98` | `-1.5` | `0.43` |
  | **Vertical Supports / Endplates** | `Not Evaluated` | `Not Evaluated` | `Not Evaluated` | `Not Evaluated` |

* **Flow Field & Wake Features:**
  * **Maximum velocity in the domain:** `70 m/S`
  * **Recirculation Zones:** `There are two major recirculation zones in the ventral zone of each wing, while the top one excels in span the bottom one does so in intensisty`


* **Key Findings:**
  1. **Downforce & Drag Breakdown:** At $40\text{ m/s}$, the rear wing assembly generates `-489.39` N of downforce and `247.6` N of drag, with the `bottom` wing contributing the larger share of downforce (`-348.18` N).
  2. **Multi-Element Slot Interaction:** High-momentum flow accelerated through the slot between the bottom and top elements (`V_max = 70 m/s`) energizes the upper element's suction side and delays boundary-layer separation.
  3. **Wake & Recirculation Structure:** Downstream of the trailing edges and behind the vertical endplate supports, distinct low-pressure recirculation zones and tip vortices form, accounting for the induced and pressure drag components.

---

## 6. Model Limitations
* **Limitations:** Steady-state RANS formulation (`SST k-omega`) time-averages inherently unsteady vortex shedding in the wake; isolated rear wing geometry neglects upstream car body, wheels, and ground-effect wake interactions; 5 prism layers may require finer near-wall resolution ($y^+ \approx 1$) to capture incipient separation onset with higher fidelity.

---

## 7. Files in This Folder
* `README.md` — Case study documentation.
* `Ansys_Fluent_Simulation_Report_Spoiler.pdf` — Contours, velocity vectors, residuals, and force plots.
