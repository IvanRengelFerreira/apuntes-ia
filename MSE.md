El error cuadratico medio es la funcion de perdida que usamos para problemas de regresion, se usara para entrenar al modelo y minimizar el error.


![[Pasted image 20251227171311.png]]

yi --> valor real
y(w,xi) --> prediccion
^2 --> se eleva al cuadrado para invalidar errores negativos y penalizar los grandes. 2^2 = 4 pero 10^2 = 100 MUCHO MAS GRANDE

finalmente se divide entre  n y se calcula la media de la suma del cuadrado de toddos los errores.
