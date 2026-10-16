# La Función Objetivo
> $Z = 𝑓(𝚡⃗)$   

> Tu Brújula en el Mapa de Decisiones

La **Función Objetivo**: 

Es la diana de cualquier problema de optimización. Si el **Espacio de Decisión** es todo el mapa, y la **Región Factible** es los mares por donde tu barco puede navegar *realmente*, la Función Objetivo es esa **brújula mágica** que te dice: "¡Por aquí está el tesoro!".

En Optimización no solo quieres estar en un lugar posible, quieres el *mejor* lugar. ¿Qué significa "mejor"? Eso lo define tu Función Objetivo.

*   ¿Buscas la cima de la montaña más alta (maximizar beneficio, satisfacción)?
*   ¿O el punto más bajo en el valle (minimizar coste, riesgo, error)?

En esencia, la Función Objetivo ($f(\mathbf{x})$) es una **calculadora de valor**. Toma cualquiera de tus decisiones posibles (un punto $\mathbf{x}$ en tu espacio de decisión, como `x1` y `x2` en nuestro problema de la fruta) y te devuelve un número: la "puntuación" de esa decisión. 

Si alguna vez has visto el Tiempo Meteorológico en las noticias puedes visualizar la Función Objetivo como un mapa de calor que se superpone a tu "país" (región factible), donde cada color indica la temperatura en esa región: cada valor de $Z$. En optimización normalmente buscamos el lugar más frío o más cálido en este mapa. 

Matemáticamente, lo expresamos como:

$$ Z = f(\mathbf{x}) $$

donde $\mathbf{x}$ es el vector de tus variables de decisión. Queremos encontrar la $\mathbf{x}$ dentro de nuestra **Región Factible** que hace que este $Z$ sea el más grande o el más pequeño posible.

```py
import numpy as np
import matplotlib.pyplot as plt

# Definimos la función objetivo
def f(x, y):
    return -(x - 3)**2 + -(y - 3)**2 + x * y

# Creamos una cuadrícula de valores para x e y
x_vals = np.linspace(0, 12, 400)
y_vals = np.linspace(0, 12, 400)
X, Y = np.meshgrid(x_vals, y_vals)
Z = f(X, Y)

# Creamos el mapa de calor (Heatmap) usando un mapa de color térmico ('coolwarm')
plt.figure(figsize=(8, 7))
heatmap = plt.imshow(Z, extent=[0, 12, 0, 12], origin='lower', cmap='coolwarm', aspect='auto')

# Añadimos detalles estéticos
plt.colorbar(heatmap, label='Valor de Z = f(x,y)')
plt.contour(X, Y, Z, levels=20, colors='black', alpha=0.15) # Líneas de contorno oscuras para mayor contraste térmico
plt.xlabel('$x_1$')
plt.ylabel('$x_2$')
plt.title('Mapa de $f(x,y) = -(x-3)^2 - (y-3)^2 + xy$')
plt.grid(True, linestyle='--', alpha=0.5)
plt.show()

```

<img width="679" height="629" alt="image" src="https://github.com/user-attachments/assets/d3737956-d9c7-4e67-afe6-7cafdcad9842" />
