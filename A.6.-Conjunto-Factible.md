## Conjunto Factible

> Los mares donde viajas.

Cuando tienes tienes un montón de reglas en este juego de la optimización, cada regla es una **restricción**. ¿Recuerdas ese "universo de posibilidades" que era nuestro espacio de decisión? Pues bien, cada restricción es como una pared, o un corte, un muro que te impide ir más allá.

Si un mapa te indica el territorio, tu barco te restringe a los mares.

### Intersecciones:

Hay algunas rectas que marcan lineas rojas que no podemos pasar. Cuando estas líneas son un corte recto en nuestro mapa, las llamamos "Lineales". 

Si tengo una regla que dice "no puedes gastar más de 10 euros", eso corta mi universo frutal. Y si añado otra regla: "tampoco puedes comprar más de 5 kilos", eso hace *otro corte*. Cada restricción lineal corta un pedazo de nuestro espacio, dejando solo el lado "permitido".

###  Poliedros:
> ¡La forma que queda!

Cuando tienes muchas de estas **intersecciones** de restricciones lineales, ¿qué forma obtienes? Pues, si te fijas, obtienes una figura con "caras planas". En matemáticas, a estas figuras de muchas caras les llamamos **poliedros**.

Piensa en un cubo, o en una pirámide, o en cualquier forma hecha con líneas rectas y superficies planas. Ese es el "espacio permitido" que nos dejan las reglas.

### Regiones: Nuestro patio de juegos

Así que, después de todos esos recortes, la forma que queda (el poliedro) es nuestra **región factible**. Este es el *verdadero* tablero del juego, el lugar donde todas las reglas se cumplen a la vez. Cada punto dentro de esta región es una solución válida. Si tu problema es encontrar el mejor desayuno, tu región factible es el conjunto de todas las combinaciones de fruta que puedes comprar y que cumplen con tu presupuesto y tu capacidad para llevarlas.

**En resumen**: Empiezas con todo un universo de opciones, las restricciones van haciendo **intersecciones**, estas intersecciones **moldean un poliedro**, y ese poliedro es nuestra **región factible**. Es el espacio donde buscamos nuestra solución óptima, ¡ni más ni menos!