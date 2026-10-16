```py
from typing import Callable, List
import numpy as np

def is_numeric(obj):
    return isinstance(obj, (int, float))

class Variable:
    def __init__(self, name: str, lower=0, upper=np.inf):
        # Enforce: lower bound must be <= upper bound
        if lower > upper:
            raise ValueError(f"Lower bound ({lower}) cannot be greater than upper bound ({upper}) for variable '{name}'")

        self.name = name
        self.lower = lower
        self.upper = upper

    def __repr__(self):
        # Display the variable and its bounds, and value if set
        value_str = f" = {self.value}" if self.value is not None else ""
        return f"{self.name} ∈ [{self.lower}, {self.upper}]{value_str}"

    # Overload operators
    def __neg__(self):
        # Example: -x
        result = Variable(f"-{self.name}")
        result.lower = -self.upper
        result.upper = -self.lower
        if self.value is not None:
            result.value = -self.value
        return result

    def __add__(self, other):
        # Example: x + y or x + 5
        if isinstance(other, Variable):
            # Adding two variables
            result = Variable(f"({self.name} + {other.name})")
            result.lower = self.lower + other.lower
            result.upper = self.upper + other.upper
            if self.value is not None:
                if other.value is not None:
                    result.value = self.value + other.value
        elif is_numeric(other):
            # Adding a variable and a constant
            result = Variable(f"({self.name} + {other})")
            result.lower = self.lower + other
            result.upper = self.upper + other
            if self.value is not None:
                result.value = self.value + other
        else:
            return NotImplemented
            #-- Let Python handle addition if other type has __radd__
        return result

    def __radd__(self, other):
        return self.__add__(other)
        #-- For commutative operations

    def __sub__(self, other):
        return self + (-other)

    def __rsub__(self, other):
        return  other + (-self)

    def __mul__(self, other):
         # Example: 2 * x
        if is_numeric(other):
            result = Variable(f"({other} {self.name})")
            if other == 0:
                result.lower = 0
                result.upper = 0
                result.value = 0
            elif other > 0:
                result.lower = self.lower * other
                result.upper = self.upper * other
                if self.value is not None:
                    result.value = self.value * other
            elif other < 0:
                result.lower = self.upper * other
                result.upper = self.lower * other
                if self.value is not None:
                    result.value = self.value * other
            else:
                raise ValueError(f"Invalid multiplication factor: {other}")
            return result

        elif isinstance(other, Variable):
            result = Variable(f"({self.name}{other.name})")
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
        # Handle cases like x * 2
        return self.__mul__(other) # For commutative operations

    def __le__(self, other):
        ## Reinforce the Less than or equal
        if is_numeric(other):
            result = Variable(f"({self.name}")
            if self.lower <= other:
                result.lower = self.lower
                result.upper = other
            else:
                raise ValueError(f"Invalid range [{self.lower}..{self.upper}] ≤ {other} is empty.")
        if isinstance(other, Variable):
            result = Variable(f"({self.name}≤{other.name}")
            if self.lower <= other.upper:
                result.upper = min(
                    self.upper, other.upper
                    )
                result.upper = other
            else:
                raise ValueError(f"Invalid range [{self.lower}..{self.upper}] ≤ [{other.lower}..{other.upper}] is empty.")
        return result

    def __ge__(self, other):
        ## Reinforce the Greater than or equal
        if is_numeric(other):
            result = Variable(f"({self.name}")
            if self.upper >= other:
                result.lower = other
                result.upper = self.upper
            else:
                raise ValueError(f"Invalid range [{self.lower}..{self.upper}] ≥ {other} is empty.")
        if isinstance(other, Variable):
            result = Variable(f"({self.name}≥{other.name}")
            if self.upper >= other.lower:
                result.upper = max(
                    self.lower, other.lower
                    )
                result.upper = other
            else:
                raise ValueError(f"Invalid range [{self.lower}..{self.upper}] ≥ [{other.lower}..{other.upper}] is empty.")
        return result

    def __and__(self, other):
        return Variable(
            f"{self.name}∩{other.name}",
            lower=max(self.lower, other.lower),
            upper=min(self.upper, other.upper))

    def __or__(self, other):
        return Variable(
            f"{self.name}∪{other.name}",
            lower=min(self.lower, other.lower),
            upper=max(self.upper, other.upper))

    def __contains__(self, value):
        return self.lower <= value <= self.upper

    def __call__(self):
        return self.value

    def __abs__(self):
        return self.upper - self.lower
```