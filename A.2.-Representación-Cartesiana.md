# Representación Cartesiana

---

## El Espacio Cartesiano: Cada Punto, Una Decisión

Imagina nuestro dilema frutal como un vasto terreno de elecciones.

Cada punto en este plano $(x_1, x_2)$ representa una *decisión única* sobre cuántos kilos de manzanas ($x_1$) y plátanos ($x_2$) podrías comprar.

Por ejemplo:

*   El punto **(1, 0)** significa: 1 kilo de manzanas, 0 de plátanos.
*   El punto **(3, 4)** significa: 3 kilos de manzanas, 4 de plátanos.
*   El punto **(0, 5)** significa: 0 kilos de manzanas, 5 de plátanos.

Cada uno de estos puntos es una 'jugada' diferente en tu "partida" por el desayuno. La belleza de este espacio es que puedes visualizar cualquier combinación concebible. Antes de pensar en el coste o la capacidad de tu cesta, ¡todo es posible aquí!

```py
# Define some example points (decisions)
points = {
    '(1, 0)': (1, 0), # 1 manzana, 0 plátanos
    '(3, 4)': (3, 4), # 3 manzanas, 4 plátanos
    '(0, 5)': (0, 5), # 0 manzanas, 5 plátanos
    '(2, 2)': (2, 2), # 2 manzanas, 2 plátanos
    '(5, 1)': (5, 1)  # 5 manzanas, 1 plátano
    }

# Create the plot
plt.figure(figsize=(8, 8))

# Plot each point and label it
for label, (x1, x2) in points.items():
    plt.plot(x1, x2, 'o', markersize=8, label=label)
    plt.text(x1 + 0.1, x2 + 0.1, f'{x1} manzanas \n {x2} plátanos', fontsize=9)

# Set plot limits and labels
plt.xlim(-0.5, 6)
plt.ylim(-0.5, 6)
plt.xlabel(r'$x_1$ (Kilos de Manzanas)')
plt.ylabel(r'$x_2$ (Kilos de Plátanos)')
plt.title('Desayunos: Cada Punto es una Posibilidad')
plt.grid(True, linestyle='--', alpha=0.6)
plt.legend(title='Decisiones Puntuales')
plt.gca().set_aspect('equal', adjustable='box')
plt.show()
```
<img width="500"  alt="image" src="https://github.com/user-attachments/assets/7c4d85a4-01d7-4754-8992-f5d2992ef8b1" />

---

