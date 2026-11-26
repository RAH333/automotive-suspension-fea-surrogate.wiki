# Physics & Design of Experiments (DOE) Formulation

The `src/physics_solver.py` module models an automotive suspension control arm subjected to cantilever bending loads, capturing geometric nonlinearities and fatigue behavior.

## 1. Material Baseline Properties
By default, the solver models structural alloy steel with the following baseline properties:
* **Yield Strength ($\sigma_y$):** $350.0\text{ MPa}$
* **Elastic Modulus ($E$):** $205.0\text{ GPa}$ ($205,000\text{ MPa}$)
* **Effective Cross-Section Width ($b$):** $45.0\text{ mm}$

## 2. Governing Structural Equations
For a given arm length ($L$), thickness ($t$), fillet radius ($r$), and applied load ($F$):

* **Second Moment of Area ($I$):**
  $$I = \frac{b \cdot t^3}{12}$$
* **Section Modulus ($S$):**
  $$S = \frac{I}{t / 2}$$
* **Stress Concentration Factor ($K_t$):** Accounts for localized stress risers at geometric transitions:
  $$K_t = 1.0 + 1.8 \cdot e^{-0.25 r}$$
* **Peak Von Mises Equivalent Stress ($\sigma_{\max}$):**
  $$\sigma_{\max} = \left(\frac{F \cdot L}{S}\right) \cdot K_t$$
* **Maximum Tip Deflection ($\delta_{\max}$):**
  $$\delta_{\max} = \frac{F \cdot L^3}{3 \cdot E \cdot I}$$
* **Safety Factor ($SF$) & Basquin Fatigue Life ($N_f$):**
  $$SF = \frac{\sigma_y}{\sigma_{\max}}, \quad N_f = 10^6 \left(\frac{\sigma_y}{1.4 \cdot \sigma_{\max}}\right)^{3.2}$$

## 3. Latin Hypercube Sampling (DOE) Bounds
To achieve uniform space-filling coverage across the design space, `generate_doe_dataset()` samples four continuous variables using `scipy.stats.qmc.LatinHypercube`:

| Parameter | Variable Name | Lower Bound | Upper Bound | Unit |
| :--- | :--- | :---: | :---: | :---: |
| **Arm Length** | `length_mm` | 280.0 | 360.0 | mm |
| **Wall Thickness** | `thickness_mm` | 10.0 | 22.0 | mm |
| **Fillet Radius** | `fillet_radius_mm` | 2.0 | 10.0 | mm |
| **Applied Load** | `load_n` | 1500.0 | 4500.0 | N |
