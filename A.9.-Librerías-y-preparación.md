```python

def Analyze(f,x):
    df_dx = diff(f, x)
    dx_0 = solve(df_dx, x)
    print(f"Critical Point(s) at {x} = {dx_0}")

    d2f_dx2 = diff(df_dx,x)
    for x_i in dx_0:
        f_i = f.subs(x, x_i)
        df_i = df_dx.subs(x, x_i)
        ddf_i = d2f_dx2.subs(x, x_i)
        print(f"{x}={x_i}")
        print(f"├ f({x})= {f}")
        print(f"├─ f({x_i})= {f_i}")
        print(f"├ df/d{x}({x})= {df_dx}")
        print(f"├─ df/d{x}({x_i})= {df_i}")
        print(f"├ d2f/d{x}2 = {d2f_dx2}")
        print(f"├─ d2f/d{x}2({x_i}) = {ddf_i}")
        try:
            if ddf_i > 0:
                print(f"╰ f({x_i}) is a minimum ╰╯")
            if ddf_i < 0:
                print(f"╰ f({x_i}) is a maximum ╭╮")
        except TypeError:
            print(f"╰╮ f({x_i}) is undetermined ╭╯")

```

---

```python
x, y = symbols('x y')
f = 2 * (x - 5) * (y-2)**2
Analyze(f, x)
Analyze(f, y)
PolyAnalyze(f,(x,y))
```
```txt
Critical Point(s) at x = []
Critical Point(s) at y = [2]
y=2
├ f(y)= (2*x - 10)*(y - 2)**2
├─ f(2)= 0
├ df/dy(y)= (2*x - 10)*(2*y - 4)
├─ df/dy(2)= 0
├ d2f/dy2 = 4*x - 20
├─ d2f/dy2(2) = 4*x - 20
╰╮ f(2) is undetermined ╭╯

============================================================
 ANALYSIS OF MULTIVARIABLE FUNCTION
============================================================

Gradient:
 ∂f/∂x = 2*(y - 2)**2
 ∂f/∂y = (2*x - 10)*(2*y - 4)

Critical points found:
[{y: 2}]

Hessian matrix:
Matrix([[0, 4*y - 8], [4*y - 8, 4*x - 20]])

------------------------------------------------------------
 Point: {y: 2}
------------------------------------------------------------
 f(x) = (2*x - 10)*(y - 2)**2
 f({y: 2}) = 0

 Gradient at this point:
  ∂f/∂x = 0
  ∂f/∂y = 0

 Hessian at this point:
Matrix([[0, 0], [0, 4*x - 20]])

 Eigenvalues: [0, 4*(x - 5)]
CANNOT CLASSIFY — eigenvalues depend on free variables: [0, 4*(x - 5)]
```