# Ejercicio 2
Dado el siguiente problema lineal:

$$
\begin{matrix}
max  & 3x_1 & + & 2x_2 \\
s.a. & x_1 & + & 2x_2 & ≤ 6\\
     & 2x_1 & + & x_2 & ≤ 8\\
     & -x_1 & + & x_2 & ≤ 1 \\
     &      &   & x_2 & ≤ 2  \\
x_1,x_2 & ≥0 &  \\
 &  &  \\
\end{matrix}
$$

```py
import matplotlib.pyplot as plt
import numpy as np

# Define the constraints
# x1 + 2x2 <= 6  => x2 <= (6 - x1)/2
# 2x1 + x2 <= 8  => x2 <= 8 - 2x1
# -x1 + x2 <= 1  => x2 <= 1 + x1
# x2 <= 2

x = np.linspace(0, 5, 400)
y1 = (6 - x) / 2
y2 = 8 - 2 * x
y3 = 1 + x
y4 = 2

# Plot the feasible region
plt.figure(figsize=(8, 6))
plt.plot(x, y1, label=r'$x_1 + 2x_2 \leq 6$')
plt.plot(x, y2, label=r'$2x_1 + x_2 \leq 8$')
plt.plot(x, y3, label=r'$-x_1 + x_2 \leq 1$')
plt.axhline(y=y4, color='purple', linestyle='-', label=r'$x_2 \leq 2$')
plt.axvline(x=0, color='gray', linestyle='--')
plt.axhline(y=0, color='gray', linestyle='--')

# Fill the feasible region
plt.fill_between(x, 0, np.minimum(np.minimum(np.minimum(y1, y2), y3), y4),
    where=(x>=0) & (np.minimum(np.minimum(np.minimum(y1, y2), y3), y4)>=0),
    color='skyblue', alpha=0.25)

# Add the gradient vector of the objective function (3, 2)
plt.quiver(0, 0, 3, 2, color='gold', scale=1, angles='xy', scale_units='xy', label=r'$\nabla z = (3, 2)$')


plt.xlim(0, 5)
plt.ylim(0, 5)
plt.xlabel(r'$x_1$')
plt.ylabel(r'$x_2$')
plt.title('Region Factible')
plt.legend()
plt.grid(True)
plt.show()
```

<img width="682" alt="image" src="https://github.com/user-attachments/assets/02383257-a21c-4a30-8b87-c88d9cb4bc7c" />


1. Representa gráficamente la región factible del problema.

```py
import matplotlib.pyplot as plt
import numpy as np

# Define the constraints
# x1 + 2x2 <= 6  => x2 <= (6 - x1)/2
# 2x1 + x2 <= 8  => x2 <= 8 - 2x1
# -x1 + x2 <= 1  => x2 <= 1 + x1
# x2 <= 2

x = np.linspace(0, 5, 400)
y1 = (6 - x) / 2
y2 = 8 - 2 * x
y3 = 1 + x
y4 = 2

# Plot the feasible region
plt.figure(figsize=(8, 6))
plt.plot(x, y1, label=r'$x_1 + 2x_2 \leq 6$')
plt.plot(x, y2, label=r'$2x_1 + x_2 \leq 8$')
plt.plot(x, y3, label=r'$-x_1 + x_2 \leq 1$')
plt.axhline(y=y4, color='purple', linestyle='-', label=r'$x_2 \leq 2$')
plt.axvline(x=0, color='gray', linestyle='--')
plt.axhline(y=0, color='gray', linestyle='--')

# Fill the feasible region
plt.fill_between(x, 0, np.minimum(np.minimum(np.minimum(y1, y2), y3), y4),
    where=(x>=0) & (np.minimum(np.minimum(np.minimum(y1, y2), y3), y4)>=0),
    color='skyblue', alpha=0.25)

# Add the gradient vector of the objective function (3, 2)
plt.quiver(0, 0, 3, 2, color='gold', scale=1, angles='xy', scale_units='xy', label=r'$\nabla z = (3, 2)$')


plt.xlim(0, 5)
plt.ylim(0, 5)
plt.xlabel(r'$x_1$')
plt.ylabel(r'$x_2$')
plt.title('Region Factible')
plt.legend()
plt.grid(True)
plt.show()
```

<img width="682"  alt="image" src="https://github.com/user-attachments/assets/9788cb4e-9739-4485-ac69-1829191c15eb" />

---

# 6. Dada la siguiente tabla del simplex en un problema de minimización:

v.b. | 1 | -2 | -1  | 1   | M   | 0   | 0 | $b_0$
-----|---|----|-----|-----|-----|-----|---|-------
x    | 1 |  0 | 2:3 | 1:3 | 1:3 |-1:3 | 0 | 2
y    | 0 | 1  | 1:3 | 2:3 | 2:3 | 1:3 | 0 | 7
$s^+_3$ | 3 | 0 | 0 | 4 | 1 | 0 | 0   | 1 | 6
__r__ | 0 | 0 | -1 | 2 | $M+1$  | 1   | 0 | 12


---

# 8.1) Resuelve por el algoritmo de escalado afín de paso largo los siguientes problemas lineales

$$
\begin{matrix}
max  & x_1 & + & 2x_2 & + & x_3\\
s.a. & 2x_1 & + & x_2 & + & x_3 & = 12\\
& x_1 & - & 2x_2 & + & 2x_3 & = 12\\
x_1,x_2, x_3 & ≥0 &  \\
 &  &  \\
\end{matrix}
$$


```py
import subprocess

try:
    # Run the Ada executable
    # communicate() sends input to stdin and reads output from stdout and stderr
    process = subprocess.Popen(["./ada_greeter"], stdin=subprocess.PIPE, stdout=subprocess.PIPE, stderr=subprocess.PIPE, text=True)

    # Send input to the Ada program and get the output
    stdout, stderr = process.communicate(input="Colab User\n")

    # Print the output
    print("Ada Program Output:")
    print(stdout)

    if stderr:
        print("Ada Program Errors:")
        print(stderr)

except FileNotFoundError:
    print("Error: The Ada executable 'ada_greeter' was not found.")
except Exception as e:
    print(f"An error occurred: {e}")
```


```py
from manim import *

class FeasibleRegion(Scene):
    def construct(self):
        axes = Axes(
            x_range=[0, 6, 1],
            y_range=[0, 6, 1],
            x_length=6,
            y_length=6,
            axis_config={"include_numbers": True},
            x_axis_config={"numbers_with_zero_on_right": True, "font_size": 24},
            y_axis_config={"font_size": 24},
            tips=False,
        )

        x_label = axes.get_x_axis_label(r"$x_1$").shift(DOWN * 0.5)
        y_label = axes.get_y_axis_label(r"$x_2$").shift(LEFT * 0.5)

        self.play(Create(axes), Write(x_label), Write(y_label))
        self.wait()
```

```py
class FeasibleRegion(Scene):
    def construct(self):
        axes = Axes(
            x_range=[0, 6, 1],
            y_range=[0, 6, 1],
            x_length=6,
            y_length=6,
            axis_config={"include_numbers": True},
            x_axis_config={"numbers_with_zero_on_right": True, "font_size": 24},
            y_axis_config={"font_size": 24},
            tips=False,
        )

        x_label = axes.get_x_axis_label(r"$x_1$").shift(DOWN * 0.5)
        y_label = axes.get_y_axis_label(r"$x_2$").shift(LEFT * 0.5)

        self.play(Create(axes), Write(x_label), Write(y_label))

        # Define the functions for the inequality constraints
        def constraint1(x):
            return (6 - x) / 2

        def constraint2(x):
            return 8 - 2 * x

        def constraint3(x):
            return 1 + x

        def constraint4(x):
            return 2

        # Create the lines for each constraint
        constraint_line1 = always_redraw(
            lambda: axes.plot(
                constraint1, x_range=[0, 6], color=BLUE
            ).set_stroke(width=2)
        )
        constraint_line2 = always_redraw(
            lambda: axes.plot(
                constraint2, x_range=[0, 4], color=RED
            ).set_stroke(width=2)
        )
        constraint_line3 = always_redraw(
            lambda: axes.plot(
                constraint3, x_range=[0, 5], color=GREEN
            ).set_stroke(width=2)
        )
        constraint_line4 = always_redraw(
            lambda: axes.plot(
                constraint4, x_range=[0, 6], color=PURPLE
            ).set_stroke(width=2)
        )

        # Create a VGroup of all constraint lines
        constraint_lines = VGroup(
            constraint_line1, constraint_line2, constraint_line3, constraint_line4
        )

        # Play the creation of the constraint lines
        self.play(Create(constraint_lines))

        # Wait after the animation
        self.wait()

```

```py
import numpy as np
from manim import *

class FeasibleRegion(Scene):
    def construct(self):
        axes = Axes(
            x_range=[0, 6, 1],
            y_range=[0, 6, 1],
            x_length=6,
            y_length=6,
            axis_config={"include_numbers": True},
            x_axis_config={"numbers_with_zero_on_right": True, "font_size": 24},
            y_axis_config={"font_size": 24},
            tips=False,
        )

        x_label = axes.get_x_axis_label(r"$x_1$").shift(DOWN * 0.5)
        y_label = axes.get_y_axis_label(r"$x_2$").shift(LEFT * 0.5)

        self.play(Create(axes), Write(x_label), Write(y_label))

        # Define the functions for the inequality constraints
        def constraint1(x):
            return (6 - x) / 2

        def constraint2(x):
            return 8 - 2 * x

        def constraint3(x):
            return 1 + x

        def constraint4(x):
            return 2

        # Create the lines for each constraint
        constraint_line1 = always_redraw(
            lambda: axes.plot(
                constraint1, x_range=[0, 6], color=BLUE
            ).set_stroke(width=2)
        )
        constraint_line2 = always_redraw(
            lambda: axes.plot(
                constraint2, x_range=[0, 4], color=RED
            ).set_stroke(width=2)
        )
        constraint_line3 = always_redraw(
            lambda: axes.plot(
                constraint3, x_range=[0, 5], color=GREEN
            ).set_stroke(width=2)
        )
        constraint_line4 = always_redraw(
            lambda: axes.plot(
                constraint4, x_range=[0, 6], color=PURPLE
            ).set_stroke(width=2)
        )

        # Create a VGroup of all constraint lines
        constraint_lines = VGroup(
            constraint_line1, constraint_line2, constraint_line3, constraint_line4
        )

        self.play(Create(constraint_lines))

        # Calculate the vertices of the feasible region
        # Intersection of x2=0 and x1=0: (0, 0)
        # Intersection of x1=0 and x2<=1+x1 => x2=1: (0, 1)
        # Intersection of x2=1+x1 and x2=2: 2 = 1 + x1 => x1 = 1. (1, 2)
        # Intersection of x2=2 and x1 + 2x2 = 6 => x1 + 4 = 6 => x1 = 2. (2, 2)
        # Intersection of x1 + 2x2 = 6 and 2x1 + x2 = 8:
        # x1 = 6 - 2x2
        # 2(6 - 2x2) + x2 = 8
        # 12 - 4x2 + x2 = 8
        # 12 - 3x2 = 8
        # 3x2 = 4 => x2 = 4/3
        # x1 = 6 - 2(4/3) = 6 - 8/3 = (18-8)/3 = 10/3. (10/3, 4/3)
        # Intersection of 2x1 + x2 = 8 and x2 = 0: 2x1 = 8 => x1 = 4. (4, 0)

        vertices = [
            axes.coords_to_point(0, 0),
            axes.coords_to_point(0, 1),
            axes.coords_to_point(1, 2),
            axes.coords_to_point(2, 2),
            axes.coords_to_point(10/3, 4/3),
            axes.coords_to_point(4, 0)
        ]

        feasible_region_polygon = Polygon(*vertices, fill_color=YELLOW, fill_opacity=0.5, stroke_color=YELLOW)

        # Add the polygon to the scene below the lines
        self.play(FadeIn(feasible_region_polygon, run_time=2))

        self.wait(2)

```

```py
import numpy as np
from manim import *

class FeasibleRegion(Scene):
    def construct(self):
        axes = Axes(
            x_range=[0, 6, 1],
            y_range=[0, 6, 1],
            x_length=6,
            y_length=6,
            axis_config={"include_numbers": True},
            x_axis_config={"numbers_with_zero_on_right": True, "font_size": 24},
            y_axis_config={"font_size": 24},
            tips=False,
        )

        x_label = axes.get_x_axis_label(r"$x_1$").shift(DOWN * 0.5)
        y_label = axes.get_y_axis_label(r"$x_2$").shift(LEFT * 0.5)

        self.play(Create(axes), Write(x_label), Write(y_label))

        # Define the functions for the inequality constraints
        def constraint1(x):
            return (6 - x) / 2

        def constraint2(x):
            return 8 - 2 * x

        def constraint3(x):
            return 1 + x

        def constraint4(x):
            return 2

        # Create the lines for each constraint
        constraint_line1 = always_redraw(
            lambda: axes.plot(
                constraint1, x_range=[0, 6], color=BLUE
            ).set_stroke(width=2)
        )
        constraint_line2 = always_redraw(
            lambda: axes.plot(
                constraint2, x_range=[0, 4], color=RED
            ).set_stroke(width=2)
        )
        constraint_line3 = always_redraw(
            lambda: axes.plot(
                constraint3, x_range=[0, 5], color=GREEN
            ).set_stroke(width=2)
        )
        constraint_line4 = always_redraw(
            lambda: axes.plot(
                constraint4, x_range=[0, 6], color=PURPLE
            ).set_stroke(width=2)
        )

        # Create a VGroup of all constraint lines
        constraint_lines = VGroup(
            constraint_line1, constraint_line2, constraint_line3, constraint_line4
        )

        self.play(Create(constraint_lines))

        # Calculate the vertices of the feasible region
        # Intersection of x2=0 and x1=0: (0, 0)
        # Intersection of x1=0 and x2<=1+x1 => x2=1: (0, 1)
        # Intersection of x2=1+x1 and x2=2: 2 = 1 + x1 => x1 = 1. (1, 2)
        # Intersection of x2=2 and x1 + 2x2 = 6 => x1 + 4 = 6 => x1 = 2. (2, 2)
        # Intersection of x1 + 2x2 = 6 and 2x1 + x2 = 8:
        # x1 = 6 - 2x2
        # 2(6 - 2x2) + x2 = 8
        # 12 - 4x2 + x2 = 8
        # 12 - 3x2 = 8
        # 3x2 = 4 => x2 = 4/3
        # x1 = 6 - 2(4/3) = 6 - 8/3 = (18-8)/3 = 10/3. (10/3, 4/3)
        # Intersection of 2x1 + x2 = 8 and x2 = 0: 2x1 = 8 => x1 = 4. (4, 0)

        vertices = [
            axes.coords_to_point(0, 0),
            axes.coords_to_point(0, 1),
            axes.coords_to_point(1, 2),
            axes.coords_to_point(2, 2),
            axes.coords_to_point(10/3, 4/3),
            axes.coords_to_point(4, 0)
        ]

        feasible_region_polygon = Polygon(*vertices, fill_color=YELLOW, fill_opacity=0.5, stroke_color=YELLOW)

        # Add the polygon to the scene below the lines
        self.play(FadeIn(feasible_region_polygon, run_time=2))

        # Add text label for the feasible region
        feasible_text = Text("Feasible Region", font_size=24, color=BLACK)

        # Position the text within the feasible region (adjust position manually if needed)
        # A possible position is near the center of the feasible region
        text_position = axes.coords_to_point(2, 1)
        feasible_text.move_to(text_position)

        self.play(Write(feasible_text))


        self.wait(2)
```