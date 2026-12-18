# 3-Bed Adiabatic Ammonia Converter Optimization (Python, Pyomo)

Steady-state kinetic modeling and constrained optimization of a three-bed adiabatic Haber–Bosch converter (`150 bar`, `1,000 kmol/h` feed, `1,000 kg` total catalyst) using Temkin–Pyzhev kinetics.

## Main files
* `ammonia_converter_optimization.ipynb` — Jupyter notebook implementing the kinetic rate function, `T_opt` search (`Nelder-Mead`), 16-variable NLP (`SLSQP`), `T–ξ` trajectory plot, and catalyst-staging MINLP (`Pyomo` + `Bonmin`).
* `report.pdf` — Equations, catalyst parameters, trajectory plots, and optimization tables.

## Key results
| Case | Catalysts (Bed 1 / 2 / 3) | Optimal `y_H2,0` [-] | Max NH₃ output [kmol/h] |
| :--- | :---: | :---: | :---: |
| NLP (`SciPy SLSQP`) | A / A / A | 0.6455 | 99.56 |
| MINLP (`Pyomo / Bonmin`) | A / B / C | 0.6274 | **116.16** (+16.7%) |

## How to run
1. Install dependencies: `pip install numpy matplotlib scipy pyomo idaes-pse` followed by `idaes get-extensions`.
2. Open `ammonia_converter_optimization.ipynb` in Jupyter or Google Colab and run all cells from top to bottom.
