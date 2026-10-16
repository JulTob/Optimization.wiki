```py
!pip install cvxpy
```
```py
import cvxpy as cp

x1 = cp.Variable(nonneg=True)
x2 = cp.Variable(nonneg=True)

constraints = [
    x1 + 2*x2 <= 6,
    2*x1 + x2 <= 8,
    -x1 + x2 <= 1,
    x2 <= 2
]

objective = cp.Maximize(3*x1 + 2*x2)
problem = cp.Problem(objective, constraints)
problem.solve()

print(f"x1 = {x1.value:.2f}, x2 = {x2.value:.2f}")
print(f"Optimal value (Z) = {problem.value:.2f}")

```
> ```
> x1 = 3.33, x2 = 1.33
> Optimal value (Z) = 12.67
> ```



```python
import cvxpy as cp

# Variables
x = cp.Variable()
y = cp.Variable()

# Objective
objective = cp.Minimize((x - 2)**2 + (y - 1)**2)

# Solve
problem = cp.Problem(objective)
problem.solve()

print("Optimum:", x.value, y.value)

```
> `Optimum: 2.0 1.0`