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

```python
import matplotlib.pyplot as plt
import numpy as np
from sympy import symbols
from sympy.utilities.lambdify import lambdify # Added import for lambdify

x = symbols('x')
f_sympy = 2 * (x - 5) * (x-2)**2

# Convert sympy expression to a callable function for numpy
f_callable = lambdify(x, f_sympy, 'numpy')

# Generate x values for plotting
x_values = np.linspace(0, 6, 400)
y_values = f_callable(x_values)

# Critical points from previous analysis
critical_points_x = [2, 4]
critical_points_y = [f_callable(val) for val in critical_points_x]

plt.figure(figsize=(10, 6))
plt.plot(x_values, y_values, label=r'$f(x) = 2(x - 5)(x - 2)^2$', color='blue')

# Plot and label critical points
plt.scatter(2, f_callable(2), color='red', s=100, zorder=5, label='Máximo local (x=2)')
plt.text(2, f_callable(2) + 2, f'Máx: ({2:.2f}, {f_callable(2):.2f})', color='red', ha='center')

plt.scatter(4, f_callable(4), color='green', s=100, zorder=5, label='Mínimo local (x=4)')
plt.text(4, f_callable(4) - 4, f'Mín: ({4:.2f}, {f_callable(4):.2f})', color='green', ha='center')

plt.title('Gráfica de $f(x) = 2(x - 5)(x - 2)^2$ con Puntos Críticos')
plt.xlabel('x')
plt.ylabel('f(x)')
plt.grid(True)
plt.axhline(0, color='gray', linewidth=0.5)
plt.axvline(0, color='gray', linewidth=0.5)
plt.legend()
plt.show()
```
<img width="853" height="551" alt="image" src="https://github.com/user-attachments/assets/d49376c2-3e45-4037-b6d6-5c64fa6b877c" />



---
