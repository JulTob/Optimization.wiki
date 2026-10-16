```py
from typing import Callable, List
import numpy as np

def is_numeric(obj):
    return isinstance(obj, (int, float))

class Variable:
    def __init__(self, name: str, lower=0, upper=np.inf):
        if lower > upper:
            raise ValueError(f"Lower bound ({lower}) cannot be greater than upper bound ({upper}) for variable '{name}'")

        self.name = name
        self.lower = lower
        self.upper = upper
        self.value = None
        self.link_func = None
        self.dependencies = []
        self.listeners = []

    def link(self, func: Callable, *dependencies: "Variable"):
        """Establish a reactive connection to automatically compute this variable's value."""
        self.link_func = func
        self.dependencies = list(dependencies)
        for dep in dependencies:
            dep.listeners.append(self)
        self.update()

    def set(self, value: float):
        """Explicitly set a value and trigger updates for any listening (linked) variables."""
        if value < self.lower or value > self.upper:
            raise ValueError(f"Value {value} violates bounds [{self.lower}, {self.upper}] for '{self.name}'")
        self.value = value
        self.notify_listeners()

    def update(self):
        """Recompute value if this variable is linked to dependencies."""
        if self.link_func and self.dependencies:
            dep_values = [dep.value for dep in self.dependencies]
            if any(val is None for val in dep_values):
                self.value = None
            else: 
                self.value = self.link_func(*dep_values)
            self.notify_listeners()

    def notify_listeners(self):
        """Notify all dependent variables that this variable's value has changed."""
        for listener in self.listeners:
            listener.update()

    def __repr__(self):
        value_str = f" = {self.value}" if self.value is not None else ""
        return f"{self.name} ∈ [{self.lower}, {self.upper}]{value_str}"

    def __neg__(self):
        result = Variable(f"-{self.name}")
        result.lower = -self.upper
        result.upper = -self.lower
        if self.value is not None:
            result.value = -self.value
        return result

    def __add__(self, other):
        if isinstance(other, Variable):
            result = Variable(f"({self.name} + {other.name})")
            result.lower = self.lower + other.lower
            result.upper = self.upper + other.upper
            if self.value is not None and other.value is not None:
                result.value = self.value + other.value
        elif is_numeric(other):
            result = Variable(f"({self.name} + {other})")
            result.lower = self.lower + other
            result.upper = self.upper + other
            if self.value is not None:
                result.value = self.value + other
        else:
            return NotImplemented
        return result

    def __radd__(self, other):
        return self.__add__(other)

    def __sub__(self, other):
        return self + (-other)

    def __rsub__(self, other):
        return other + (-self)

    def __mul__(self, other):
        if is_numeric(other):
            result = Variable(f"({other} * {self.name})")
            if other == 0:
                result.lower = 0
                result.upper = 0
                result.value = 0
            elif other > 0:
                result.lower = self.lower * other
                result.upper = self.upper * other
                if self.value is not None:
                    result.value = self.value * other
            else:
                result.lower = self.upper * other
                result.upper = self.lower * other
                if self.value is not None:
                    result.value = self.value * other
            return result
        elif isinstance(other, Variable):
            result = Variable(f"({self.name} * {other.name})")
            result.lower = min(
                self.lower * other.lower,
                self.lower * other.upper,
                self.upper * other.lower,
                self.upper * other.upper,
            )
            result.upper = max(
                self.lower * other.lower,
                self.lower * other.upper,
                self.upper * other.lower,
                self.upper * other.upper,
            )
            if self.value is not None and other.value is not None:
                result.value = self.value * other.value
        else:
            return NotImplemented
        return result

    def __rmul__(self, other):
        return self.__mul__(other)

    def __le__(self, other):
        if is_numeric(other):
            result = Variable(f"({self.name} <= {other})")
            if self.lower <= other:
                result.lower = self.lower
                result.upper = other
            else:
                raise ValueError(f"Invalid range [{self.lower}..{self.upper}] <= {other} is empty.")
        elif isinstance(other, Variable):
            result = Variable(f"({self.name} <= {other.name})")
            if self.lower <= other.upper:
                result.upper = min(self.upper, other.upper)
            else:
                raise ValueError(f"Invalid range [{self.lower}..{self.upper}] <= [{other.lower}..{other.upper}] is empty.")
        return result

    def __ge__(self, other):
        if is_numeric(other):
            result = Variable(f"({self.name} >= {other})")
            if self.upper >= other:
                result.lower = other
                result.upper = self.upper
            else:
                raise ValueError(f"Invalid range [{self.lower}..{self.upper}] >= {other} is empty.")
        elif isinstance(other, Variable):
            result = Variable(f"({self.name} >= {other.name})")
            if self.upper >= other.lower:
                result.lower = max(self.lower, other.lower)
            else:
                raise ValueError(f"Invalid range [{self.lower}..{self.upper}] >= [{other.lower}..{other.upper}] is empty.")
        return result

    def __and__(self, other):
        return Variable(
            f"({self.name} ∩ {other.name})",
            lower=max(self.lower, other.lower),
            upper=min(self.upper, other.upper)
        )

    def __or__(self, other):
        return Variable(
            f"({self.name} ∪ {other.name})",
            lower=min(self.lower, other.lower),
            upper=max(self.upper, other.upper)
        )

    def __contains__(self, value):
        return self.lower <= value <= self.upper

    def __call__(self):
        return self.value

    def __abs__(self):
        return self.upper - self.lower

```

```py
from typing import List, Union

class Constraint:
    def __init__(
            self,
            coefficients: List[float],
            variables: List['Variable'],
            sense: str = "<=",
            value: float = 0.0,
            name: str = None
            ):
        if len(coefficients) != len(variables):
            raise ValueError("Number of coefficients must match number of variables.")

        # Contract-style checks
        if sense not in {"<=", ">=", "=="}:
            raise ValueError(f"Invalid constraint sense '{sense}'. Must be one of <=, >=, ==.")

        self.coefficients = coefficients
        self.variables = variables
        self.sense = sense
        self.value = value
        self.name = name or f"C_{id(self)}"

    def evaluate(self):
        """Compute the numeric value of the LHS if variables have assigned values."""
        total = 0
        for coef, var in zip(self.coefficients, self.variables):
            if var.value is None:
                raise ValueError(f"Variable '{var.name}' has no value assigned.")
            total += coef * var.value
        return total

    def is_satisfied(self):
        """Check if the constraint is satisfied given variable values."""
        delta = 1e-9
        val = self.evaluate()
        if self.sense == "<=":
            return val <= self.value + delta
        if self.sense == ">=":
            return val >= self.value - delta
        if self.sense == "==":
            return abs(val - self.value) < delta

    def __repr__(self):
        lhs = " + ".join(
            f"{coef}·{var.name}" for coef, var in zip(self.coefficients, self.variables)
        )
        return f"{lhs} {self.sense} {self.value}"
```