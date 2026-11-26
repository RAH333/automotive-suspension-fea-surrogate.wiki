# Customization & Usage Guide

## 1. Installation & Execution
Clone the repository and run the full pipeline from the project root:

```bash
git clone https://github.com
cd automotive-suspension-fea-surrogate
pip install -r requirements.txt
mkdir -p data

# 1. Generate DOE simulation data
python src/physics_solver.py

# 2. Train and validate the ML surrogate model
python src/surrogate_model.py

# 3. Run automated verification rubric on a sample design
python src/verification_rubric.py

# 4. Execute physical constraint unit tests
pytest
```

## 2. Customizing Simulation Parameters
You can adapt `src/physics_solver.py` to test different materials, sample sizes, or load regimes:

* **Simulate Aerospace/Lightweight Aluminum:** Update the default arguments in `ControlArmPhysicsModel.__init__()` to `yield_strength_mpa=275.0` and `elastic_modulus_gpa=69.0`.
* **Scale Dataset Size:** Change `n_samples=250` in `generate_doe_dataset()` to generate larger training sets (e.g., `n_samples=1000`).
* **Modify Load & Geometry Ranges:** Adjust `lower_bounds` and `upper_bounds` inside `generate_doe_dataset()` to explore heavy-duty vehicle loads or compact geometries.
