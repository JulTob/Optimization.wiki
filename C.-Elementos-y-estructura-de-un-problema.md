## 🗺️ Espacio de decisión $𝕏⃗$ (Decision Space)

$$
\text{
Todas las combinaciones imaginables de las dimensiones de decisión.
}$$

*El* **espacio de decisión** es **todo el universo de posibilidades**, todas las combinaciones posibles, donde viven tus variables de decisión 🪐.

```python
x = symbols('x')
f = 2 * (x - 5) * (x-2)**2
Analyze(f,x)
```
> ```txt
> Critical Point(s) at x = [2, 4]
> x=2
> ├ f(x)= (x - 2)**2*(2*x - 10)
> ├─ f(2)= 0
> ├ df/dx(x)= 2*(x - 2)**2 + (2*x - 10)*(2*x - 4)
> ├─ df/dx(2)= 0
> ├ d2f/dx2 = 12*x - 36
> ├─ d2f/dx2(2) = -12
> ╰ f(2) is a maximum ╭╮
> x=4
> ├ f(x)= (x - 2)**2*(2*x - 10)
> ├─ f(4)= -8
> ├ df/dx(x)= 2*(x - 2)**2 + (2*x - 10)*(2*x - 4)
> ├─ df/dx(4)= 0
> ├ d2f/dx2 = 12*x - 36
> ├─ d2f/dx2(4) = 12
> ╰ f(4) is a minimum ╰╯
> ```

Antes de aplicar restricciones.

Si tus variables son $( x_1 )$ y $( x_2 )$, entonces este espacio podría ser, por ejemplo:

$$
\mathbb{R}^2_+
$$

➡️ Es decir: el conjunto de todas las combinaciones posibles que pueden tomar tus variables, antes de aplicar ninguna restricción del problema.

```python
from manim import *

class RadarFeasibleRegion(Scene):
    def construct(self):
        # Create arrows for x1 and x2 axes
        x1_axis = Arrow(ORIGIN, 3 * RIGHT, buff=0, color=RED)
        x2_axis = Arrow(ORIGIN, 3 * UP, buff=0, color=GREEN)

        # Add labels to the axes
        x1_label = MathTex(r"x_1").next_to(x1_axis.get_end(), RIGHT)
        x2_label = MathTex(r"x_2").next_to(x2_axis.get_end(), UP)

        # Create the feasible region polygon (a square in the first quadrant)
        feasible_region = Polygon(
            ORIGIN,
            3 * RIGHT,
            3 * RIGHT + 3 * UP,
            3 * UP,
            fill_color="#FFFF00",  # Yellow color
            fill_opacity=0.2,
            stroke_width=0,
            )

        # Add objects to the scene
        self.play(Create(x1_axis), Write(x1_label))
        self.play(Create(x2_axis), Write(x2_label))
        self.play(FadeIn(feasible_region))

        # Add label for the Decision Space
        decision_space_label = MathTex(r"\mathbb{X} ;\text{ Decision Space}", color="#FFFF00").move_to(1.5*RIGHT + 1.5*UP) # Adjust position as needed

        self.play(Write(decision_space_label))


        self.wait(2)
```
```py
%%manim -v WARNING -qm --renderer=cairo RadarFeasibleRegion
```
<img width="200"   alt="image" src="https://github.com/user-attachments/assets/d042a242-7720-4e37-a741-621733c5bad7" />
<img width="200"  alt="image" src="https://github.com/user-attachments/assets/7f76006b-bcb3-458c-b5eb-0a7b1c2380cc" />


## ⛔ Restricciones

*Recortes* o límites del espacio permitido.  

Son ecuaciones o desigualdades que recortan las dimensiones de decisión.

```mermaid
---
config:
  theme: base
  themeVariables:
    cScale0: "#FFF"
    cScale1: "#FFF"
    cScale3: "#F00"
    cScale4: "#00F"
    cScale5: "#0F0"

    radar:
      curveOpacity: 0.3
      graticuleColor: "#889"
      axisColor: "#88F"
      legendFontColor: "#88F"
      legendFontSize: 50px

---
radar-beta
  title Conditions Space
  axis x1["x1"], x2["x2"], x3["x3"]
  min 0
  graticule polygon
  showLegend true
  curve function["f(x)"]{ x1:3, x2:2, x3:3}
  curve function["2f(x)"]{ x1:6, x2:4, x3:6 }

  curve condition1["Condition 1"]{ x1:1, x2:1, x3:3}
  curve condition2["Condition 2"]{ x1:0, x2:3, x3:2}
  curve condition3["Condition 3"]{ x1:1, x2:1, x3:1}


```


## 🗾 Conjunto factible
> (Feasible Set)

El **conjunto factible** (o **región factible**) es el **subconjunto del espacio de decisión** que **cumple todas las restricciones** del problema ⚙️.

$$
S = { x \in \mathbb{R}^n : g_i(x) \ge 0, ; h_j(x) = 0 }
$$

➡️ Es decir: el lugar donde **las decisiones son posibles y válidas** según las reglas del problema.

```python
from manim import *

class DecisionVsFeasible(Scene):
    def construct(self):
        # Ejes
        axes = Axes(
            x_range=[0, 6.5, 1],
            y_range=[0, 6.5, 1],
            axis_config={"color": WHITE},
            x_length=6,
            y_length=6,
        ).add_coordinates()

        # Etiquetas de ejes
        x_label = MathTex("x_1", color=RED).next_to(axes.x_axis.get_end(), DOWN)
        y_label = MathTex("x_2", color=GREEN).next_to(axes.y_axis.get_end(), LEFT)

        # --- ESPACIO DE DECISIÓN (x1, x2 ≥ 0) ---
        decision_area = Polygon(
            axes.c2p(0, 0),
            axes.c2p(6, 0),
            axes.c2p(6, 6),
            axes.c2p(0, 6),
            fill_color=YELLOW,
            fill_opacity=0.2,
            stroke_width=0,
            )
        decision_label = Text("Espacio de decisión 𝕏", color=YELLOW, font_size=30)
        decision_label.move_to(axes.c2p(2.5, 5.3))

        # --- CONJUNTO FACTIBLE (restricciones) ---
        # Restricciones: x1 + 2x2 ≤ 6, 2x1 + x2 ≤ 8, -x1 + x2 ≤ 1, x2 ≤ 2, x1 >= 0, x2 >= 0
        # Vertices of the feasible region:
        # (0, 0) - Intersection of x1=0 and x2=0
        # (0, 1) - Intersection of x1=0 and -x1 + x2 = 1
        # (1, 2) - Intersection of -x1 + x2 = 1 and x2 = 2
        # (2, 2) - Intersection of x2 = 2 and x1 + 2x2 = 6
        # (10/3, 4/3) - Intersection of x1 + 2x2 = 6 and 2x1 + x2 = 8
        # (4, 0) - Intersection of 2x1 + x2 = 8 and x2 = 0

        feasible_area = Polygon(
            axes.c2p(0, 0),
            axes.c2p(0, 1),
            axes.c2p(1, 2),
            axes.c2p(2, 2),
            axes.c2p(10/3, 4/3),
            axes.c2p(4, 0),
            fill_color=GOLD,
            fill_opacity=0.3,
            stroke_width=2,
            stroke_color=YELLOW_D,
        )
        feasible_label = Text("Region factible S", color=GOLD_B, font_size=30)
        feasible_label.move_to(axes.c2p(2, 1.2)) # Adjust position as needed

        # --- Rectas de restricción ---
        line1 = axes.plot(lambda x: (6 - x) / 2, color=BLUE, x_range=[0, 6])
        line2 = axes.plot(lambda x: 8 - 2 * x, color=ORANGE, x_range=[0, 4])
        line3 = axes.plot(lambda x: 1 + x, color=GREEN_B, x_range=[0, 5]) # Added line for -x1 + x2 <= 1
        line4 = axes.plot(lambda x: 2, color=PURPLE, x_range=[0, 6]) # Added line for x2 <= 2

        line1_label = MathTex("x_1 + 2x_2 = 6", color=BLUE).next_to(axes.c2p(3, 1.5), UP)
        line2_label = MathTex("2x_1 + x_2 = 8", color=ORANGE).next_to(axes.c2p(2, 3.8), RIGHT)
        line3_label = MathTex("-x_1 + x_2 = 1", color=GREEN_B).next_to(axes.c2p(0.5, 2.5), LEFT) # Label for -x1 + x2 <= 1
        line4_label = MathTex("x_2 = 2", color=PURPLE).next_to(axes.c2p(4, 2), UP) # Label for x2 <= 2


        # Animaciones
        self.play(Create(axes), Write(x_label), Write(y_label))
        self.play(FadeIn(decision_area))
        self.play(Write(decision_label))
        self.wait(0.5)
        # Include all constraint lines in the animation
        self.play(Create(line1), Create(line2), Create(line3), Create(line4))
        # Include all line labels in the animation
        self.play(Write(line1_label), Write(line2_label), Write(line3_label), Write(line4_label))
        self.wait(0.5)
        self.play(FadeIn(feasible_area))
        self.play(Write(feasible_label))

        self.wait(2)
```
> ```
> %%manim -qm -v WARNING --renderer=cairo DecisionVsFeasible
> ```
> <img width="200" alt="image" src="https://github.com/user-attachments/assets/6c4b3bc2-c495-4883-b2d4-c339e9b487cc" />
> <img width="200" alt="image" src="https://github.com/user-attachments/assets/d7633c7c-7f67-4f45-ac41-e319e9c8b50b" />


## 🎯 Función Objetivo $𝑓(𝑥)$

$𝚏(𝑥)∈ℝ$

$$ \text{
    Mide qué tan “buena” es una decisión
}
$$

Transforma cada elección en un “desempeño” (beneficio, coste, etc.).


La función objetivo indica lo que queremos maximizar o minimizar. Por ejemplo:
- 💰 beneficios
- ⚙️ eficiencia de materiales
- 📏 distancia
- ⚡️ energía

```mermaid
graph TD
A[Situación real] --> B(Modelización)
B --> C[Variables]
B --> D[Restricciones]
B --> E[Función objetivo]
C & D & E --> F{Problema de optimización}
F --> G[Solución]
G --> H[Validación & Uso]
```

Es una regla que asigna a cada punto del espacio de decisión un valor de “desempeño”.

#### Ejemplo

$$
\text{Maximizar } Z = 3x_1 + 2x_2
$$

➡️ Aquí, cada unidad de $(x_1)$ aporta $3$ unidades al resultado, y cada $(x_2)$ aporta $2$.

```python
import matplotlib.pyplot as plt
import numpy as np

# Define the objective function
def objective_function(x1, x2):
    return 3 * x1 + 2 * x2

# Define the range for x1 and x2
x1_range = np.linspace(0, 5, 100)
x2_range = np.linspace(0, 5, 100)

# Create a grid of x1 and x2 values
X1, X2 = np.meshgrid(x1_range, x2_range)

# Calculate the corresponding Z values
Z = objective_function(X1, X2)

# Create the heatmap
plt.figure(figsize=(8, 6))
plt.imshow(Z, extent=[0, 5, 0, 5], origin='lower', cmap='viridis', aspect='auto')
plt.colorbar(label='Z value')
plt.xlabel('$x_1$')
plt.ylabel('$x_2$')
plt.title('Heatmap of Objective Function $Z = 3x_1 + 2x_2$')
plt.grid(True)
plt.show()
```
<img width="655" alt="image" src="https://github.com/user-attachments/assets/6b8cb802-09a0-4a5f-a4eb-d23034a5e423" />


El objetivo es encontrar el punto del área factible que **maximiza** $( Z )$ — como buscar la **cima de una colina dentro de un mapa** 🏔️.


As a visualization method of multivariable situations, it is apt to use Radarplots. They use lines to represent multivalued properties. The results, thou, do not translate to geometry.


#### Ejemplo:
En una pastelería local, el coste asocioado a una tanda de pasteles de caramelo se calcula con la siguiente ecuación:

$ C = 50 + (s - 2)^2$
with
- C = Coste [€]
- s = kilogramos de dulces a realizar.
- 50€: coste fijo por abrir cocina.

```python
# Create an array of integers from 0 to 9
quantity = np.arange(10)


# Define the cost function
def cost(q):
  return (50 + 5 * ((q-2)**2))

# Plot cost versus quantity
plt.clf()
plt.plot(quantity, cost(quantity))
plt.xlabel('Cantidad')
plt.ylabel('Coste [€]')
plt.show()
```
<img width="571" alt="image" src="https://github.com/user-attachments/assets/934dff29-7f50-4160-b0c3-cf097e783533" />

¿Podrías decir a simple vista dónde ocurre el valor óptimo?


---

```python
def profit(q):
    # Assuming a revenue of 20€ per unit of quantity
    revenue = 20 * q
    return revenue - cost(q)

# Calculate the profit for every quantity
profits = profit(quantity)

# Find the maximum profit
max_profit = max(profits)

# Find the optimal quantity
max_profit_ind = np.argmax(profits)
optimal_quantity = quantity[max_profit_ind]

# Print the results
print(f"You need to print {optimal_quantity*1000} magazines to make the maximum profit of ${max_profit*1000:.2f}.")
```
> `You need to print 4000 magazines to make the maximum profit of $10000.00.`

---
### Ejercicio:

Minimize $f(x)=(x−2)^2+1$

```python
x = cp.Variable()
objective = cp.Minimize((x - 2)**2 + 1)
problem = cp.Problem(objective)
problem.solve()
print(x.value)
```
```python
import matplotlib.pyplot as plt
import numpy as np
import cvxpy as cp

# Define the function
def f(x):
    return (x - 2)**2 + 1

# Generate x values
x_values = np.linspace(-1, 5, 100) # Adjust the range as needed

# Calculate corresponding y values
y_values = f(x_values)

# Create the plot
plt.figure(figsize=(8, 6))
plt.plot(x_values, y_values, label=r'$f(x)=(x-2)^2+1$')
plt.xlabel('x')
plt.ylabel('f(x)')
plt.title('Plot of $f(x)=(x-2)^2+1$')
plt.grid(True)
plt.legend()

# Get the optimal x value from the previous cell (assuming it has been run)
# We need to re-solve the problem here to get access to x.value
x = cp.Variable()
objective = cp.Minimize((x - 2)**2 + 1)
problem = cp.Problem(objective)
problem.solve()
optimal_x = x.value

# Mark the optimal point on the plot
if optimal_x is not None:
    optimal_y = f(optimal_x)
    plt.plot(optimal_x, optimal_y, 'ro', markersize=8, label=f'Optimal x = {optimal_x:.2f}') # 'ro' for red circle marker
    plt.axvline(x=optimal_x, color='r', linestyle='--', label=f'x = {optimal_x:.2f}') # Add a vertical dashed line at optimal x
    plt.legend()


plt.show()
```
<img width="686"  alt="image" src="https://github.com/user-attachments/assets/6dafe9bc-8088-494b-b10d-1fa699d64a53" />


## ⭐ Solución óptima

$$ \text{
    El mejor punto dentro del área permitida
}
$$

# Problemas de Optimización
$$
min:  {f(x): x∈𝓕} 
$$
$$
x∊ℝⁿ
$$

$$
min \; f(x) 
$$
$$  
\text{sujeto a  } x∈𝓕 
$$
$$
x∈ℝⁿ
$$

$$
\text{min }
f(x) 
$$
$$
\text{sujeto a: } 
$$
$$
C(x) ≤ \vec{0}
$$

## Maximizar:
El mismo problema puede describir un problema de maximización ejecutando los siguientes cambios:

| minimization    | maximization |
|--------|-----|
| min    | max |
| $f(x)$ | $-f(x)$ |
| x | x |

# Solución

Un modelo de optimización tiene solución ${ x^⛤ }$ si:
${ x^⛤ }$ es factible

Factible:  
$$
x^⛤∈𝓕
$$

${ x^⛤ }$  es un Óptimo Local,
Si

$$
∃ε :  \{ ε>0  
\\
∀x: \{  
    | x^⛤- x | <  ε
    \} 
\\
f (x^⛤)  ≤  f (x)   
\\
\}
$$

```python
from manim import *
from manim.utils.color import rgb_to_color  # ✅ add this
import numpy as np
import matplotlib.pyplot as plt

class HeatmapOptimumPoints(Scene):
    def construct(self):
        axes = Axes(
            x_range=[0, 3, 1],
            y_range=[0, 3, 1],
            axis_config={"color": GRAY_A},
            tips=False
        ).add_coordinates()
        x_label = MathTex("x_1").next_to(axes.x_axis.get_end(), DOWN)
        y_label = MathTex("x_2").next_to(axes.y_axis.get_end(), LEFT)
        self.play(Create(axes), Write(x_label), Write(y_label))

        def f(x, y):
            return (x - 1)**2 + (y - 1)**2 + 0.3*np.sin(3*x)*np.cos(3*y)

        res = 40
        x = np.linspace(0, 3, res)
        y = np.linspace(0, 3, res)
        X, Y = np.meshgrid(x, y)
        Z = f(X, Y)
        Z_norm = (Z - Z.min()) / (Z.max() - Z.min())
        cmap = plt.get_cmap("plasma")

        dots = VGroup()
        for i in range(res):
            for j in range(res):
                val = Z_norm[i, j]
                r, g, b = cmap(val)[:3]
                color = rgb_to_color([r, g, b])  # ✅ conversion
                dot = Dot(
                    point=axes.c2p(x[j], y[i]),
                    radius=0.05,
                    color=color
                )
                dots.add(dot)

        self.play(LaggedStart(*[FadeIn(d, scale=0.6) for d in dots], lag_ratio=0.001))
        self.wait(0.5)

        x_star = axes.c2p(1, 1)
        opt_point = Dot(x_star, color=YELLOW, radius=0.07)
        opt_label = MathTex("x^{\\star}", color=YELLOW).next_to(opt_point, UR)
        self.play(FadeIn(opt_point), Write(opt_label))

        eps_circle = Circle(radius=0.4, color=GOLD, stroke_opacity=0.8).move_to(x_star)
        eps_label = MathTex("\\varepsilon", color=GOLD).next_to(eps_circle, UP)
        self.play(Create(eps_circle), Write(eps_label))

        explanation = Tex(
            r"En el punto $x^{\star}$, todos los puntos en su entorno ",
            r"tienen valores $f(x)$ mayores $\Rightarrow$ es un mínimo local.",
            font_size=28
        ).arrange(DOWN).to_edge(DOWN)
        self.play(Write(explanation))
        self.wait(10)
```
> <img width="300" alt="image" src="https://github.com/user-attachments/assets/d7b396fe-1ad8-4c94-a905-ba41515d2679" />


# 🧱 The Conceptual Model



Optimization problems can be represented abstractly as:


$$
\min_{x \in 𝕏⃗}  ⠀⠀⠀⠀ f(x) 
$$
⠀⠀
$$
\quad \text{subject to} 
$$
$$ ⠀⠀⠀⠀⠀⠀⠀
\quad g_i(x) \le 0 
$$
$$ ⠀⠀⠀⠀⠀⠀⠀⠀⠀
 h_j(x) = 0
$$


So you’ll want three components:

1. **Decision Variables** → $(x_i)$
2. **Objective Function** → $(f(x))$
3. **Constraints** → $(g_i(x))$, $(h_j(x))$



```py
# Test creating Variable objects

# Valid variable creation
x1 = Variable("x1", lower=0, upper=10)
print(f"Created variable: {x1}")

x2 = Variable("x2", lower=-5)
print(f"Created variable: {x2}")

x3 = Variable("x3", upper=100)
print(f"Created variable: {x3}")

x4 = Variable("x4") # Default bounds (0 to infinity)
print(f"Created variable: {x4}")

# Attempt to create a variable with invalid bounds (should raise ValueError)
try:
    invalid_var = Variable("invalid_x", lower=10, upper=5)
    print(f"Unexpectedly created variable: {invalid_var}")
except ValueError as e:
    print(f"Successfully caught expected error: {e}")

# Test accessing attributes
print(f"x1 name: {x1.name}, lower bound: {x1.lower}, upper bound: {x1.upper}")
```
> ```txt
> Created variable: x1 ∈ [0, 10]
> Created variable: x2 ∈ [-5, inf]
> Created variable: x3 ∈ [0, 100]
> Created variable: x4 ∈ [0, inf]
> Successfully caught expected error: Lower bound (10) cannot be greater than upper bound (5) for variable 'invalid_x'
> x1 name: x1, lower bound: 0, upper bound: 10
> ```

---

```txt
# Test overloaded operators for Variable objects

# Create some Variable instances
x = Variable("x", lower=1, upper=5)
y = Variable("y", lower=2, upper=10)

print(f"Original variable x: {x}")
print(f"Original variable y: {y}")
print("-" * 20)

# Test negation
neg_x = -x
print(f"Negation of x (-x): {neg_x}")
print("-" * 20)

# Test addition
sum_xy = x + y
print(f"Addition x + y: {sum_xy}")

sum_x_const = x + 5
print(f"Addition x + 5: {sum_x_const}")

sum_const_y = 10 + y
print(f"Addition 10 + y: {sum_const_y}")
print("-" * 20)

# Test multiplication
mul_x_const = 2 * x
print(f"Multiplication 2 * x: {mul_x_const}")

mul_const_y = y * 3
print(f"Multiplication y * 3: {mul_const_y}")

mul_x_y = x * y
print(f"Multiplication xy: {mul_x_y}")

print("-" * 20)
le_x_y = x <= y
print(f"x <= y: {le_x_y}")
ge_x_y = x >= y
print(f"x >= y: {ge_x_y}")

and_x_y = x & y
print(f"x & y: {and_x_y}")

or_x_y = x | y
print(f"x | y: {or_x_y}")

```

> ```txt
> Original variable x: x ∈ [1, 5]
> Original variable y: y ∈ [2, 10]
> --------------------
> Negation of x (-x): -x ∈ [-5, -1]
> --------------------
> Addition x + y: (x + y) ∈ [3, 15]
> Addition x + 5: (x + 5) ∈ [6, 10]
> Addition 10 + y: (y + 10) ∈ [12, 20]
> --------------------
> Multiplication 2 * x: (2 * x) ∈ [2, 10]
> Multiplication y * 3: (3 * y) ∈ [6, 30]
> Multiplication xy: (x * y) ∈ [2, 50]
> --------------------
> x <= y: (x <= y) ∈ [0, 5]
> x >= y: (x >= y) ∈ [2, inf]
> x & y: (x ∩ y) ∈ [2, 5]
> x | y: (x ∪ y) ∈ [1, 10]
> ```

---
```py
x1 = Variable("x1", lower=0)
x2 = Variable("x2", lower=0)

print(f"a1: {1*x1 + 2*x2 <= 8}")
print(f"a2: {3*x1 + 1*x2 >= 4}")

x1.value = 2
x2.value = 3

c1 = Constraint([1, 2], [x1, x2], "<=", 8)
c2 = Constraint([3, 1], [x1, x2], ">=", 4)

print(c1)
    # → 1·x1 + 2·x2 <= 8
print("Satisfied:", c1.is_satisfied())
    # True, since 1*2 + 2*3 = 8
```
> ```txt
> a1: (((1 * x1) + (2 * x2)) <= 8) ∈ [0, 8]
> a2: (((3 * x1) + (1 * x2)) >= 4) ∈ [4, inf]
> 1·x1 + 2·x2 <= 8
> Satisfied: True
> ```