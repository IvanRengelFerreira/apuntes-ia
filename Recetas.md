La primera receta trata de:

![[Pasted image 20251227162723.png]]

Hay un paso que es clave, elegir el modelo.
De ahí tenemos que medir el rendimiento, hay diferentes medidas para el tipo de modelo.
Esto nos indica si el modelo va bien o mal.

==Medir rendimiento ==--> [[Funcion de perdida]]

==Entrenamos modelo== --> minimizar los pesos de la función de perdida(evitar errores grandes)

==Medir rendimiento real== --> [[Funcion de perdida]]

Esta primera receta no toma en consideración el preprocesado de los datos y la ingenieria de caracteristicas

![[Pasted image 20251227173656.png]]
En esta segunda receta, preprocesamos datos y aplicamos [[Ingeniería de características]] incluso antes de elegir nuestro modelo. Es importante saber que tipo de datos le va a gustar a nuestro modelo.

También ahora no haremos una regresión lineal simple, sino que polinómica.  Antes aceptamos líneas rectas y ahora permitimos curvas.


Ahora para la tercera receta tenemos que considerar con que datos estamos evaluando a nuestro modelo. 

![[Pasted image 20251227191000.png]]

Si le hacemos una prueba a nuestro modelo con el mismo conjunto con el que lo entrenamos, podemos hacer [[overfitting]](sobreajuste). Nuestro modelo empieza a memorizar.
En cambio, si no usamos ninguna técnica para  medir el rendimiento puede que el modelo tenga un [[underfitting]].

![[Pasted image 20251227190947.png]]


Por esto mismo aparecen los [[tipos de datos]]:
- entrenamiento
- Validación(4ta receta)
- Test

Los datos de test nos permiten hacer una prueba con datos diferentes con los que se han entrenado. Permite que nuestro modelo no memorice.
Por lo que el rendimiento se mide con los datos de test.

Para la ultima receta tenemos que agregar un conjunto de validación. Este permite tomar las decisiones que necesitemos a la hora de elegir modelos e hiperparametros. Si lo hacemos con los de test, estaríamos ajustando nuestro modelo a esos datos(overfitting)

![[Pasted image 20251227193132.png]]

Hay otro concepto importante a tomar en cuenta que es la [[validación cruzada]]. Es una forma mas compleja de dividir nuestros datos.