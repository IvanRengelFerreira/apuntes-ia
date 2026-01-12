Sirve para predecir valores de si o no, básicamente valores categóricos.
En la regresión intentamos dibujar una linea a través de los datos. Acá queremos separar los datos. 


Usamos regresores logísticos que básicamente es una clasificador. Hacemos una linea donde los datos se separen.
$$f(x) = w \cdot x + b$$
b -> es el sesgo donde cruza la linea de origen
Solo miramos el signo
Usamos de métrica la [[precision]]

Tenemos dos tipos de clasificación:

[[Binaria]]
[[Multiclase]]

Es importante la [[Ingeniería de características]] y la [[seleccion de caracteristicas]]

Y asi se veria la receta que usaremos

![[Pasted image 20260103191819.png]]

Este tema introduce el [[preprocesamiento]]

![[Pasted image 20260109184225.png]]

En los regresores logísticos tenemos que comprimir la salida para que este en valores entre 0 y 1, nos indica la probabilidad de que sea esa clase.
![[Pasted image 20260109184410.png]]

$$
\sigma(z) = \frac{1}{1+e^{-z}} 
$$

Al final la salida de este modelo seria una probabilidad por lo que la salida sin calcular se interpreta como :
![[Pasted image 20260109185304.png]]
-> logaritmo de ratio de probabilidades

El modelo completo seria:

![[Pasted image 20260109185538.png]]

Acordarme de que esto es una multiplicación de vectores: vector de pesos y de características.

A diferencia de la regresion, acá como función de perdida usamos la entropia cruzada bianaria(binary cross-entropy):

$$
\mathcal{L} = -\frac{1}{N} \sum_{i =1}^{N}[y_i log(\hat y_i) + (1-y_i) log(1 - \hat y_i)]
$$

$$
$$