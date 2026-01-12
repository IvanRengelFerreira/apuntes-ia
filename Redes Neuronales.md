---
tags:
  - TEMA5
---
Las regresiones normales son muy inflexibles, por eso las  redes neuronales quita la linealidad a los datos.

Se llaman [[Neuronas]] porque simulan el funcionamiento de estas mismas .

En redes neuronales, como lo dice su nombre, tendremos una red de neuronas divididas en tres capas:

- Entrada : Recibe los datos o características
- Oculta: Acá es donde se aprenden características cada vez mas complejas,  cuantas mas capas mas profunda es.
- Salida: Da la predicción final(dependiendo del modelo tiene un función de activación de salida)

![[Pasted image 20260110190734.png]]

Estas son las funciones de activación que es lo esencial para que las redes mejoren su aprendizaje.


## Deep Learning

A comparación de ML y las redes neuronales antiguas, Deep learning no necesita feature engineering para funciona, automatiza la extracción de características.

Ahora ya no intentamos ajustar un linea recta a los datos, construimos una estructura compleja que permita aprender hacer formas curvas, extrañas y jerárquicas.
La diferencia es conceptual y de capacidad, ilustrada perfectamente en la **Página 18**:

1. **Redes Neuronales "Clásicas" (Era 1980):**
    
    - Suelen ser poco profundas (1 o 2 capas ocultas).
        
    - **El gran problema:** Requerían **Ingeniería de Características** manual. Un humano tenía que decidir qué datos darle (ej: "calcula la densidad de píxeles oscuros y dásela a la red").
        
2. **Deep Learning (Aprendizaje Profundo):**
    
    - Son redes neuronales con **múltiples capas ocultas**.
        
    - **La gran ventaja:** **Automatizan la extracción de características**.
        
    - _Cómo funciona:_ Aprenden jerárquicamente.
        
        - Capa 1: Detecta bordes simples.
            
        - Capa 2: Combina bordes para detectar ojos o narices.
            
        - Capa 3: Combina ojos y narices para detectar caras ("George") .

![[Pasted image 20260110191248.png]]


- **Entrada (Input X):** Le das los datos (ej: la foto de un perro).
    
- **Capas (Layers):** Transforman los datos usando sus **Pesos (Weights)**. Aquí es donde ocurre la predicción .
    
- **Predicción ($Y'$):** La red dice: "Creo que es un Gato (80%)".
    
- **Función de Pérdida (Loss Function):** Comparamos con la realidad.
    
    - _Realidad:_ Era un Perro.
        
    - _Pérdida:_ "Te has equivocado por mucho". Calcula una puntuación de error .
        
- **Optimizador (Optimizer):** Aquí está la clave. El optimizador mira el error y **actualiza los pesos** para que la próxima vez falle un poco menos. (Esto se hace con _Backpropagation_

## Diseñar con diferentes tipo de problema

| **Tipo de Problema**                             | **Última Capa (Activación)**    | **Función de Pérdida (Loss)**    |
| ------------------------------------------------ | ------------------------------- | -------------------------------- |
| **Regresión** (Predecir precio)                  | **Ninguna** (Lineal / Identity) | **MSE** (Error Cuadrático Medio) |
| **Clasificación Binaria** (Sí/No)                | **Sigmoide** ($\sigma$)         | **Binary Cross-Entropy**         |
| **Clasificación Multiclase** (Gato/Perro/Pájaro) | **Softmax**                     | **Categorical Cross-Entropy**    |
**Nota sobre Softmax:** Es como una Sigmoide para muchas clases. Convierte una lista de números (ej: 2.5, 0.1, 1.2) en probabilidades que suman 1 (ej: 0.7, 0.1, 0.2) .

![[Pasted image 20260110203106.png]]


## Grafo Computacional

Es la solución al calculo de las gradientes en redes neuronales.
Un grafo acíclico dirigido cuyo nodo raíz representa la expresión matemática final y cada nodo representa subexpresiones intermedias.
Su objetivo es : Calcular automáticamente gradientes mediante el algoritmo general de backpropagation.

En este tema también hay backward-mode y forward-mode.

![[Pasted image 20260110203509.png]]

![[Pasted image 20260110203523.png]]
Uno de los problemas a la hora de hacer el descenso de gradiente es que la memoria es limitada.
Por eso aparecen formas de optimizar la memoria de las gradientes:
![[Pasted image 20260111133413.png]]

También hay  problemas con las redes neuronales ya que no son convexas, por lo que la optimización es complicada.

Para esto están los inicializadores y optimizadores:

- Inicializadores como Xavier o Clorot donde preparan los pesos para quefluyan bien desde el incio
- Optimizadores como SGD con momentum o Adam
Momentum añade velocidad, agarra inercia al bajar una pendiente
Adam va ajustando la velocidad de aprendizaje automáticamente

## Técnicas de estabilización

Batch Normalization lo que va hacer es normalizar también los datos en las salidas de capas

![[Pasted image 20260111134206.png]]

## Técnicas de Regularización

Se usa L1  y L2, pero también existe el dropout.

Esto desactiva neuronas aleatoriamente para reducir el overfitting
No deja adaptar a las neuronas 

![[Pasted image 20260111134335.png]]


Para procesar imágenes es necesario tener otro enfoque, para eso están las:

[[Convoluciones]]
