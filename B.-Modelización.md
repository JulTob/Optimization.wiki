# Modelización matemática de un problema de optimización 📝

 Consiste en ***Traducir*** un sistema concreto a un modelo abstracto de naturaleza matemática 🧠.

Una situación pasa a ser representada por variables de decisión (acciones), una función objetivo (qué queremos maximizar/minimizar) y restricciones (reglas).

El resultado es un modelo.


##  Etapas del proceso de modelización:
- definición del problema ❓,
- construcción del modelo 🏗️,
- solución ✅,
- validación 👍
- y aplicación de los resultados 🚀


### Definición del problema:

- Describir la meta y el objetivo del estudio 🎯.
- Identificar las alternativas de decisión 🤔.
- Reconocer limitaciones, restricciones y requisitos 🚧


### Construcción del modelo
Consiste en traducir la situación real a variables, funciones objetivo y restricciones.

Esto requiere elegir variables representativas 🔑, formalizar la función que se quiere optimizar 📈 y establecer el conjunto de restricciones 🔒.

```mermaid
graph TD
    A[Definición del problema] --> B(Construcción del modelo);
    B1 --> C{Solución};
    C --> D(Validación);
    C --> E[Aplicación de resultados];

    subgraph Construcción del modelo
        B
        B1[Variables de decisión]
        B2[Función objetivo]
        B3[Restricciones]
    end

    B --> B1
    B --> B2
    B --> B3

    B1 --> C{Solución};
    B2 --> C{Solución};
    B3 --> C{Solución};

    D --> B

    linkStyle default stroke:red, stroke-width:4px;

    style A fill:#949,stroke:#333,stroke-width:2px
    style B fill:#449,stroke:#333,stroke-width:2px
    style C fill:#494,stroke:#333,stroke-width:2px
    style D fill:#994,stroke:#333,stroke-width:2px
    style E fill:#499,stroke:#333,stroke-width:2px

    classDef etapa fill:#949,stroke:#333,stroke-width:2px;
    class A,B,C,D,E etapa;
```



### Implantación y validación:
Una vez obtenido el modelo y su solución, se comprueba su validez respecto al problema real ✅ y se implementan los resultados para tomar decisiones 🚦.

- Alternativas ⇌ Variables 🔑
  - `Type` = Carácter Numérico = Naturaleza de las Variables 🔢
  - Variables de decisión -> vector‑decisión
  - Las elecciones viven en el Espacio de Decisión.
- Objetivo: ∈ Función( variables) 🎯
  - Variables : Espacio Vectorial := Espacio de Decisión (𝕍⃗) 🗺️
  - Función Objetivo ⊂ Espacio Objetivo (𝔽) 📈
  - Restricciones ∊ 𝕍⃗ 🔒
  - Espacio de Decisión & Restricciones := Conjunto factible de Alternativas (𝔸⃗) , 𝔸⃗⊂𝕍⃗ ✅
- Solución ✨
  - Optimalidad ⭐
  - Análisis de Sensibilidad 🔬
- Validación 👍
- Implantación de los resultados 🚀