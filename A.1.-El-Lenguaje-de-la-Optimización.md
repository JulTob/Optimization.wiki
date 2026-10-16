## 🗺️ El Espacio de Decisión: Un Plano de Posibilidades

> El Plano de $𝕏⃗$ es un _espacio vectorial_.

Imagina por un momento, un vasto lienzo, no de tela, sino de *posibilidades*. Cada variable que puedes controlar, cada "dial" que puedes ajustar en tu problema, es un eje, una dimensión en este lienzo. Esto es tu **Espacio de Decisión**.


Cada punto en este espacio representa una combinación *única* de tus decisiones. Es la consideración total de todas las elecciones que *podrías* hacer, antes de que la realidad imponga sus límites.

¿Cuándo lo llamamos **espacio vectorial**? Cuando en él, tus decisiones se comportan con una lógica vectorial.

- Puedes "sumar" dos conjuntos de decisiones:
  - $X_1 + X_2 = X_3$
    - Dos viajes se pueden hacer como un solo viaje que vaya directamente al destino.
    - Combinar ingredientes producen un tercer ingrediente, como mezclar huevos y harina para hacer masa.
  
  
  
  
  
  
  
  
  
  
  
  
  - $𝚔·X(x,y) = X(𝚔·x,𝚔·y)$
    - Puedes "multiplicar" tus decisiones por un número.
    - Como al moverte el doble en una dirección te lleva el doble de lejos.
    - Como hacer el doble de producto con el doble de ingredientes.
    





Cada vector representa un posible estado del sistema.

Esta estructura, esta geometría abstracta, es lo que permite que las matemáticas naveguen por este mar de opciones con una precisión quirúrgica.

Es, en esencia, el *tablero* donde se librará el juego de la optimización.

---

## Variables de decisión
> $𝚡⃗$:
>>  $𝚡⃗∊𝕏⃗$   
>> $𝚡_i∈𝕏_i$

Representan las acciones que se pueden tomar, que pertenecen a un dominio $𝕏$
---


Imagina que estás al mando de una simulación muy compleja, un pequeño universo de tu problema, como un videojuego que imita la realidad. Las **variables de decisión** son los 'diales' y 'palancas', los botones y joysticks, que puedes ajustar, las 'acciones' que puedes tomar. Son las coordenadas en ese 'Espacio de Decisión' que acabamos de explorar, donde cada ajuste crea un nuevo punto, una nueva posibilidad.

Estas variables, que a menudo agrupamos en un vector $\mathbf{x}$, representan **aquello que está bajo tu control**. Por ejemplo, en nuestro dilema de la fruta, serían $x_1$ (kilos de manzana) y $x_2$ (kilos de plátano). En un problema de producción, $x_i$ podría ser la cantidad del producto $i$ a fabricar. Son las magnitudes que, al variar, cambian el estado de tu sistema y, por ende, el resultado.

¿Cómo se eligen? No se 'inventan' al azar. Se *identifican* como los elementos fundamentales que definen las opciones. Si un factor influye en tu objetivo y puedes modificarlo, es una candidata a variable de decisión. Si no puedes modificarlo, o no afecta a tu objetivo, entonces es una constante o un factor externo. Es crucial que sean magnitudes que *puedes* manipular.

Cada variable $x_i$ tiene un dominio $X_i$, es decir, el rango de valores que puede tomar. A veces es simplemente $\mathbb{R}$ (cualquier número real), otras veces son números enteros (no puedes fabricar media silla), o quizás solo valores positivos (no puedes producir cantidades negativas). Así, el conjunto de todas tus decisiones posibles es un vector $\mathbf{x} \in \mathbb{X}$, donde $\mathbb{X}$ es el producto cartesiano de los dominios individuales de cada variable.

Simple, ¿verdad? Son solo los botones que puedes pulsar para operar tu sistema.