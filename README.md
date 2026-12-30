# Numerical Methods: Linear Systems and Initial-Value Problems

**NUMERICAL METHODS · SCIENTIFIC COMPUTING**  
[Research portfolio](https://github.com/AmirHajibeygi) · [All projects](https://github.com/AmirHajibeygi?tab=repositories)

---

<div align="center">

<img src="figures/numerical-cover.png" alt="Conceptual illustration of numerical analysis." width="680">

<sub>Conceptual illustration of numerical analysis.</sub>

</div>

## Project at a glance

| | |
| --- | --- |
| **Problem** | How can linear systems and ordinary differential equations be solved numerically? |
| **Method** | Explore elimination and iterative calculations alongside Euler and Runge–Kutta exercises in Python and MATLAB. |
| **Result and scope** | The repository supplies educational implementations and runnable examples; method rankings should be checked on the actual problem. |

**Contents:** [What is included](#what-is-included) · [Run the Python exercises](#run-the-python-exercises) · [Interpretation](#interpretation)

**Related projects:** [hydraulic network solving](https://github.com/AmirHajibeygi/Hydraulic-Network-Newton-Homotopy)

---

A collection of early Python and MATLAB exercises exploring linear-system calculations and numerical methods for ordinary differential equations.

## What is included

| File | Focus |
| --- | --- |
| `Num1.py` | Interactive linear-system exercise using elimination, back substitution, and an iterative calculation. |
| `Num2.py` | Fixed initial-value example using explicit Euler and Runge–Kutta methods. |
| `Num3.py` | Interactive scalar initial-value problem using Euler and second-, third-, and fourth-order Runge–Kutta formulas. |
| `amirhajibeygi.m` | MATLAB linear-system exercise. |
| `oeuler.m` | MATLAB version of the fixed ODE example. |

## Run the Python exercises

```bash
python -m pip install -r requirements.txt
python Num2.py
```

`Num1.py` requests a matrix, right-hand side, and initial guess. `Num3.py` asks for a function, initial condition, step size, and final point. Run these interactive scripts only with inputs you trust; the symbolic-expression parser is not intended for untrusted input.

## Interpretation

These are educational implementations. The printed statements ranking the ODE methods are not error estimates and should not be treated as proof of accuracy for an arbitrary problem. Compare with a known solution and perform a step-size refinement study.

The linear-system code should be checked carefully for the chosen matrix, including pivot handling, zero divisions, singularity, and residuals. In particular, column permutations affect the ordering of unknowns and must be accounted for. The code has not been independently validated for general matrices. MATLAB is needed for the `.m` files.
