# Adam vs. Gradient Descent

Implementation and comparison of two first-order optimization methods, Adam and classic gradient descent,
on five test functions of two variables. Course project for Optimization Methods.

## What is inside

- Adam and gradient descent implemented from scratch in NumPy, with stopping by gradient norm and step size.
- Analytical gradients of all test functions derived with SymPy.
- 3D surfaces and contour plots of every function.
- A grid search over Adam hyperparameters (`alpha`, `beta1`, `beta2`) on the Rosenbrock function.
- Optimization trajectories of both methods drawn on contour maps.

## Results

Same start points, up to 5000 iterations. Adam: `alpha=0.1, beta1=0.9, beta2=0.999`. GD: `alpha=0.001` (0.0005 for Rosenbrock).

| Function | GD iterations | GD f(x*) | Adam iterations | Adam f(x*) |
|---|---|---|---|---|
| Rosenbrock | 5000 | 0.042952 | 1223 | 0.000000 |
| Elliptic | 3340 | 0.000025 | 165 | 0.000096 |
| Rastrigin | 32 | 1.989918 | 129 | 1.989968 |
| Spherical | 3514 | 0.000025 | 165 | 0.000002 |
| Power (x⁴ + y⁴) | 5000 | 0.001233 | 2900 | 0.000000 |

- On the Rosenbrock valley GD runs out of iterations while Adam reaches the minimum (1, 1).
- On simple convex functions Adam needs 20 times fewer iterations.
- On Rastrigin both methods get stuck in the same local minimum near (1, 1). Neither of them is a global method.
- On Rosenbrock the best Adam setting was `alpha=0.5, beta1=0.9, beta2=0.999`: it converged in 963 iterations, while too small a step did not converge in 1000.

## Run

```
pip install numpy pandas matplotlib scipy sympy
jupyter notebook sample.ipynb
```
