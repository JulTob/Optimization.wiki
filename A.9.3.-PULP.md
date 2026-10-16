```python
!pip install pulp
```
```python
import pulp

# Define model
model = pulp.LpProblem("Simple_LP", pulp.LpMaximize)

# Variables
x1 = pulp.LpVariable("x1", lowBound=0)
x2 = pulp.LpVariable("x2", lowBound=0)

# Objective: Maximize 3x1 + 2x2
model += 3*x1 + 2*x2

# Constraints
model += x1 + 2*x2 <= 6
model += 2*x1 + x2 <= 8
model += -x1 + x2 <= 1
model += x2 <= 2

# Solve
model.solve()

print(f"x1 = {x1.value():.2f}, x2 = {x2.value():.2f}")
print(f"Optimal value (Z) = {pulp.value(model.objective):.2f}")

```