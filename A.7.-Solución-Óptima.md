¡Muy bien! Ya sabemos dónde podemos navegar (la región factible). Ahora la pregunta es: ¿dónde está el tesoro? O, en lenguaje matemático, ¿dónde está el punto óptimo que maximiza o minimiza nuestra función objetivo?

Aquí la cosa se pone interesante, porque no todos los "mejores" son iguales. Piensa en esto como si estuvieras buscando la montaña más alta:

### ⛰️ Óptimo Local: El Rey de su Colina

Imagina que estás en un paisaje montañoso, en una noche oscura y tenebrosa, con tan solo un farol para iluminarte. Si das un paso en cualquier dirección y sientes que estás bajando, y en tu posición actual ya no puedes subir más, ¡felicidades! Estás en la cima de una colina. Esa es tu **solución óptima local**. Eres el punto más alto en tu *pequeño vecindario*, en un radio pequeño alrededor de donde estás.

Matemáticamente, si te mueves un poquito en cualquier dirección dentro de ese vecindario, tu función objetivo (la altura) no mejora (o no empeora, si estás minimizando).

$$
\text{Si } \mathbf{x}^º \text{ es un máximo local} 
$$
$$
\text{ entonces }
$$
$$
\text{para un } \varepsilon > 0 \text{ pequeño,} 
$$
$$
f( \mathbf{x}^º) \ge f(\mathbf{x}) 
$$
$$
\text{ para todo } \mathbf{x} \text{ con } \| \mathbf{x}^º - \mathbf{x} \| < \varepsilon
$$

$\varepsilon$ es la distancia que puede iluminar tu farol. 


### 🌍 Óptimo Global: ¡El Monte Everest!

Al salir el sol puedes ver el paraje en el que te encuentras mucho mejor que con tu farol. Sigues en el mismo paisaje montañoso. Puede que estés en la cima de una colina (un óptimo local), pero mirando a lo lejos, ves el pico del Monte Everest. ¡Esa es la **solución óptima global**! Es el punto que es el mejor *de todos los puntos posibles* en toda la región factible, no solo en un pequeño vecindario.

Es el pico más alto (o el valle más profundo) de *todo el mapa*.

$$
\text{Si } \mathbf{x}^º \text{ es un máximo global,} 
$$
$$
\text{ entonces} 
$$
$$
f(\mathbf{x}^º) \ge f(\mathbf{x}) 
$$
$$
 \text{ para todo } \mathbf{x} \text{ en la región factible } S
$$

### ¿Por qué importa esta diferencia?

Porque en el mundo real, ¡no siempre podemos ver a lo lejos! Muchos algoritmos de optimización son miopes: Solo ven bien de cerca. Estos algoritmos miopes se mueven paso a paso hacia lo que parece mejor *en ese momento*, sin contemplar opciones lejanas.

Si el problema es complicado (no convexo, con muchas "colinas y valles"), estos algoritmos pueden quedarse atrapados en un óptimo local, pensando que han encontrado el mejor punto, cuando en realidad hay uno mucho mejor esperándolos en otro lugar del paisaje.

¡Entender esto es crucial para saber si tu solución es realmente la mejor o solo la mejor que tu algoritmo pudo encontrar!

```py
from sympy import symbols, exp
from sympy.plotting import plot3d

x, y = symbols('x y')
f_sympy = x**2 + 2*y**2 + exp(x) # Redefine f_sympy if it's not in the current kernel state

# Plot the function using SymPy's plot3d
p = plot3d(f_sympy, (x, -2, 2), (y, -1, 1), title='SymPy 3D Plot of $f(x, y) = x^2 + 2y^2 + e^x$', show=False)

# SymPy's plot objects can be customized, e.g., view angles
p.show()
```

<img width="458" alt="image" src="https://github.com/user-attachments/assets/2049bb8d-efd8-4ab2-aa0a-114054002da5" />

El gráfico generado por `sympy.plotting.plot3d` te permite ver la superficie de la función directamente desde SymPy. Como puedes observar, es una representación funcional pero menos interactiva o visualmente atractiva que las que podemos lograr con `matplotlib` o `manim`.

Es útil para una inspección rápida, pero para visualizaciones más detalladas, estéticas o con superposiciones (como contornos, puntos críticos, o regiones factibles), es preferible la aproximación de `lambdify` con `matplotlib` o `manim`.



---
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

<img width="641" height="662" alt="image" src="https://github.com/user-attachments/assets/73e8c227-0a08-4740-a03e-82de04639fc4" />

<img width="714" height="628" alt="image" src="https://github.com/user-attachments/assets/5dcd6237-6c03-449a-938b-ba9a7e3ee7f5" />
