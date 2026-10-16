## ⛔ Restricciones.
> Conjunto Factible   
> $𝔽 ⊆ 𝕏$

> "Tras días tallando un caballo para una estatua, se acercó el niño a Miguelángelo: '¿Cómo sabías que había un caballo dentro del mármol?'. `Muy simple`, le contestó el artista. `Cuando quité todo lo que sobraba, solo quedaba el caballo.`

> Una restricción es una proposición de los valores de 𝚡⃗.
> $h​(𝚡⃗)?$    
> $h: TRUE/FALSE$

Las **Restricciones**...

Hemos explorado el vasto "universo" de nuestras decisiones. Un lienzo ilimitado donde cada punto es una combinación, por absurda que parezca, de manzanas y plátanos.

Pero la vida, como la matemática, no es un juego sin reglas. Entran en el tablero las restricciones.

¿Qué son? En esencia, los **cortes y límites** que la realidad impone a nuestro universo de decisión. No podemos gastar más del dinero que tenemos, ni llevar más de lo que cabe en nuestra cesta, ¿verdad? Cada una de estas reglas toma una porción de nuestro espacio y dice qué decisión no te vale.

De repente, ese lienzo infinito se ve transformado. Limitado. 

Las restricciones no eliminan posibilidades al azar; las **esculpen**. Cada "no puedes exceder esto" o "debes ser al menos aquello" se convierte en una línea, un plano, o una superficie curva que delimita lo permitido de lo prohibido. Y de la pura abstracción de infinitas decisiones, emergen **figuras geométricas**.

Nuestro universo de posibilidades se contrae, se define, y lo que queda es un subconjunto contorneado: el lugar donde nuestras decisiones son no solo plausibles, sino **válidas**. 

Es como si una las matemáticas, como una mano invisible, estuvieran trazando los contornos de nuestro destino.


```py
# Create the plot
plt.figure(figsize=(8, 8))

# Define the limits for the imshow background
xmin, xmax = -0.5, 6
ymin, ymax = -0.5, 6

# Create a background grid for imshow (single color)
background_color = np.full((10, 10, 3), [1.0, 0.85, 0.7], dtype=float) # Light peach/orange color
plt.imshow(background_color, extent=[xmin, xmax, ymin, ymax], origin='lower', alpha=0.5)

# Plot the axes
plt.axvline(x=0, color='gray', linestyle='-', linewidth=0.8)
plt.axhline(y=0, color='gray', linestyle='-', linewidth=0.8)

# Plot each point and label it
for label, (x1, x2) in points.items():
    plt.plot(x1, x2, 'o', markersize=8, label=label)
    plt.text(x1 + 0.1, x2 + 0.1, f'{x1} manzanas, {x2} plátanos', fontsize=9)

# --- Añadimos las restricciones y la región factible ---

# Definimos el rango para x1 (manzanas) en el que se dibujarán las líneas de restricción
x1_plot_range = np.linspace(0, xmax, 400)

# Restricción 1: Presupuesto (2*x1 + 1*x2 <= 10) => x2 <= 10 - 2*x1
x2_budget = 10 - 2 * x1_plot_range

# Restricción 2: Cantidad Máxima (x1 + x2 <= 6) => x2 <= 6 - x1
x2_max_qty = 6 - x1_plot_range

# Trazamos las líneas de las restricciones
plt.plot(x1_plot_range, x2_budget, label=r'Presupuesto: $2x_1 + x_2 \leq 10$', color='red', linestyle='--')
plt.plot(x1_plot_range, x2_max_qty, label=r'Cantidad Máx: $x_1 + x_2 \leq 6$', color='green', linestyle='--')

# Calculamos la región factible (donde se cumplen todas las restricciones y la no negatividad)
# La región factible está limitada por x1 >= 0, x2 >= 0, y el mínimo de las líneas de restricción
x2_min_constraints = np.minimum(x2_budget, x2_max_qty)
x2_feasible_region = np.maximum(0, x2_min_constraints) # Aseguramos que x2 >= 0

# Creamos una máscara para que x1 también sea >= 0
mask_x1_ge_0 = x1_plot_range >= 0

# Rellenamos la región factible
plt.fill_between(x1_plot_range, 0, x2_feasible_region, where=mask_x1_ge_0, color='lightblue', alpha=0.7, label='Región Factible')

# --- Fin de las restricciones ---

# Set plot limits and labels
plt.xlim(xmin, xmax)
plt.ylim(ymin, ymax)
plt.xlabel(r'$x_1$ (Kilos de Manzanas)')
plt.ylabel(r'$x_2$ (Kilos de Plátanos)')
plt.title('Espacio de Decisiones y Región Factible (Problema de la Fruta)')
plt.grid(True, linestyle='--', alpha=0.6)
plt.legend(title='Leyenda', loc='upper right')
plt.gca().set_aspect('equal', adjustable='box')
plt.show()
```

<img width="743" height="705" alt="image" src="https://github.com/user-attachments/assets/d425a301-9972-4e0b-83b6-ad96a4fa06da" />

