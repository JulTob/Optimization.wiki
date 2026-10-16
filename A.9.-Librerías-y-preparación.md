> `Run All` as many times as needed to fix an error in downloading libraries. It will eventually work, but the download process is heavy.
```python
# Ejecutar una vez por sesión (Colab)
# (1) Paquetes del sistema para Cairo/Pango + toolchain
!sudo apt-get update -y
!sudo apt-get install -y \
  build-essential pkg-config ninja-build \
  libcairo2-dev libpango1.0-dev libglib2.0-dev libharfbuzz-dev \
  ffmpeg
```
```python
%pip install -U pip wheel
%pip install -U manim manimpango pycairo
%pip install -U pulp cvxpy
%load_ext manim
```

----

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

```py
from sympy import diff, hessian, Matrix, solve

def PolyAnalyze(f, X):
    def is_numeric(expr):
        """Comprueba si una expresión es numérica (sin variables libres)."""
        return expr.free_symbols == set()

    print("\n" + "="*60)
    print(" ANALYSIS OF MULTIVARIABLE FUNCTION")
    print("="*60)

    # 1. Gradiente
    grad = [diff(f, var) for var in X]
    print("\nGradient:")
    for var, g in zip(X, grad):
        print(f" ∂f/∂{var} = {g}")

    # 2. Puntos críticos
    critical = solve(grad, X, dict=True)
    print("\nCritical points found:")
    print(critical)

    # 3. Hessiano
    H = hessian(f, X)
    print("\nHessian matrix:")
    print(H)

    # 4. Analizar cada punto crítico
    for p in critical:
        print("\n" + "-"*60)
        print(" Point:", p)
        print("-"*60)

        # f(p)
        f_p = f.subs(p)
        print(" f(x) =", f)
        print(f" f({p}) =", f_p)

        # grad(p)
        grad_p = [g.subs(p) for g in grad]
        print("\n Gradient at this point:")
        for var, val in zip(X, grad_p):
            print(f"  ∂f/∂{var} = {val}")

        # Hessiano evaluado
        H_p = H.subs(p)
        print("\n Hessian at this point:")
        print(H_p)

        # Clasificación por autovalores
        eig = Matrix(H_p).eigenvals()
        eigenvalues = list(eig.keys())
        print("\n Eigenvalues:", eigenvalues)

        # Clasificación
        if not all(is_numeric(ev) for ev in eigenvalues):
            print(f"CANNOT CLASSIFY — eigenvalues depend on free variables: {eigenvalues}")
            return


        if all(ev > 0 for ev in eigenvalues):
            print("\n → Local MINIMUM (Hessian definite positive)")
        elif all(ev < 0 for ev in eigenvalues):
            print("\n → Local MAXIMUM (Hessian definite negative)")
        elif any(ev < 0 for ev in eigenvalues) and any(ev > 0 for ev in eigenvalues):
            print("\n → SADDLE POINT (Hessian indefinite)")
        else:
            print("\n → INCONCLUSIVE (zero eigenvalues)")
```
```py
from sympy import symbols, exp, hessian, Matrix, solve, N, diff
from sympy.utilities.lambdify import lambdify
import numpy as np
import matplotlib.pyplot as plt

# 1. Definir variables y una función convexa en SymPy
x, y = symbols('x y')
f_sympy = x**2 + 2*y**2 + exp(x)  # Ejemplo de función convexa

print(f"Función definida: f(x, y) = {f_sympy}")

# 2. Calcular el gradiente
gradient_f = Matrix([diff(f_sympy, x), diff(f_sympy, y)])
print(f"\nGradiente de f: \n{gradient_f}")

# 3. Calcular la Hessiana
hessian_f = hessian(f_sympy, (x, y))
print(f"\nHessiana de f: \n{hessian_f}")

# Verificar la convexidad (en este caso, la Hessiana es: [[2+exp(x), 0], [0, 4]])
# Para cualquier x real, 2+exp(x) > 0 y 4 > 0. Los autovalores son 2+exp(x) y 4.
# Ambos son siempre positivos, por lo tanto, la matriz Hessiana es definida positiva para todo x,y.
# Esto confirma que la función es estrictamente convexa.

# 4. Encontrar puntos críticos (donde el gradiente es cero)
# solve(gradient_f, (x, y))  # Intenta resolver simbólicamente
# En este caso, e^x + 2x = 0 no tiene una solución simbólica simple para x.
# Por lo tanto, no podemos encontrar los puntos críticos analíticamente con solve para esta función.
print("\nPara esta función, encontrar los puntos críticos igualando el gradiente a cero no tiene una solución simbólica simple para x. SymPy.solve no puede dar una solución cerrada.\n")

# Sin embargo, podemos usar PolyAnalyze si solo queremos la estructura y clasificación
# PolyAnalyze(f_sympy, [x,y]) # Descomentar para usar la función definida previamente

# 5. Plotear la función usando Matplotlib
# Convertir la expresión SymPy a una función numérica
f_numerical = lambdify((x, y), f_sympy, 'numpy')

# Crear una malla de valores para x e y
x_vals = np.linspace(-2, 2, 100)
y_vals = np.linspace(-1, 1, 100)
X, Y = np.meshgrid(x_vals, y_vals)
Z = f_numerical(X, Y)

# Crear el gráfico 3D de la superficie
fig = plt.figure(figsize=(10, 8))
ax = fig.add_subplot(111, projection='3d')
ax.plot_surface(X, Y, Z, cmap='viridis', alpha=0.8)

ax.set_xlabel('x')
ax.set_ylabel('y')
ax.set_zlabel('f(x, y)')
ax.set_title('Superficie de la Función Convexa $f(x, y) = x^2 + 2y^2 + e^x$')
plt.show()

# Crear un gráfico de contorno para la misma función
plt.figure(figsize=(8, 7))
plt.contourf(X, Y, Z, levels=50, cmap='viridis')
plt.colorbar(label='f(x, y)')
plt.contour(X, Y, Z, levels=50, colors='black', linewidths=0.5)
plt.xlabel('x')
plt.ylabel('y')
plt.title('Curvas de Nivel de $f(x, y) = x^2 + 2y^2 + e^x$')
plt.show()
```
```txt
Función definida: f(x, y) = x**2 + 2*y**2 + exp(x)

Gradiente de f: 
Matrix([[2*x + exp(x)], [4*y]])

Hessiana de f: 
Matrix([[exp(x) + 2, 0], [0, 4]])

Para esta función, encontrar los puntos críticos igualando el gradiente a cero no tiene una solución simbólica simple para x. SymPy.solve no puede dar una solución cerrada.

```

<img width="641"  alt="image" src="https://github.com/user-attachments/assets/73e8c227-0a08-4740-a03e-82de04639fc4" />

<img width="714"  alt="image" src="https://github.com/user-attachments/assets/5dcd6237-6c03-449a-938b-ba9a7e3ee7f5" />
