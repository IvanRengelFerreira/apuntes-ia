Si intentas meter una foto en una red neuronal densa (las que vimos antes), tienes dos problemas graves:

1. **Demasiados Pesos:** Una foto pequeña de $200 \times 200$ píxeles a color tiene $120.000$ entradas. Si la conectas a una capa densa, ¡la cantidad de parámetros explota!
    
2. **Pérdida de Espacio:** Una red densa no entiende que el píxel de la esquina superior izquierda tiene relación con el que tiene al lado. Trata todos los píxeles como una lista desordenada

En lugar de conectar todo con todo, usamos una **"Linterna"** (o filtro) pequeña que se desliza por la imagen buscando patrones.

- **El Filtro (Kernel):** Es una matriz pequeña (ej. $3 \times 3$) que contiene un patrón específico (como una línea vertical).
    
- **El Escaneo:** Deslizamos este filtro por toda la imagen.
    
- **La Activación:** Cuando el filtro pasa por una zona de la imagen que se parece a su patrón, se "enciende" (da un número alto). Si no se parece, da un número bajo o negativo 2.

Antes se diseñaban los filtros a mano, ahora la red los aprende

Las CNNs modernas repiten un bloque de construcción básico:

1. **Convolución (Conv2D):** Detecta características (bordes, texturas).
    
2. **Activación (ReLU):** Añade no linealidad (pone a cero lo que no interesa).
    
3. **Pooling (MaxPooling):** Reduce el tamaño de la imagen.
    
    - _¿Por qué?_ (Página 24): Hace que la red sea más ligera y, lo más importante, le da igual si el objeto se mueve un poco (invarianza a la traslación)



Hay dos cosas importantes, el padding y el stride.

uno de los problemas surge por el tamaño de la imagen
Si es diferente al tamaño del filtro, perdemos informacion

Por eso nace el padding, es el relleno faltante a esa imagne para asi poder capturar toda la imagen

Luego esta el stride, a diferencia del padding reducimos informacion o la imagen

A veces _queremos_ reducir la imagen a propósito (para resumir información).

- **Stride ($S$):** Es el paso que da el filtro.
    
    - **Stride 1:** Mueves el filtro 1 píxel a la derecha. (Lo normal).
        
    - **Stride 2:** Mueves el filtro 2 píxeles, saltándote uno.
        
- **Efecto:** Si usas Stride 2, la imagen de salida se reduce a la **mitad** de tamaño. Es una alternativa agresiva al Pooling.


![[Pasted image 20260111152121.png]]

Esta formula es clave porque nos permite saber la salida con respecto a la entrada.


## Data augmentation

Si tienes pocas fotos, tu red las memorizará enseguida (Overfitting). Para evitarlo, usamos **Data Augmentation** para generar "datos falsos" pero realistas a partir de los que ya tienes.

- **¿Cómo funciona?** (Página 32) Tomas una foto original y le aplicas transformaciones aleatorias cada vez que la red la ve:
    
    - **Rotación:** Girarla un poco.
        
    - **Flip:** Efecto espejo (voltearla horizontalmente).
        
    - **Zoom/Escala:** Acercar o alejar.
        
    - **Traslación:** Moverla hacia un lado.
        

- **El Objetivo:** La red nunca ve la misma foto dos veces exactamente igual. Aprende que un gato es un gato aunque esté boca abajo o mirando a la izquierda. Esto mejora la generalización brutalmente.


## Transfer Learning

Esta es la técnica más importante hoy en día. En lugar de entrenar una red desde cero (que tarda semanas y requiere superordenadores), tomas una red que **ya ha sido entrenada** por gigantes (Google, Facebook) con millones de imágenes (como ImageNet) y la adaptas a tu problema

![[Pasted image 20260111152421.png]]
