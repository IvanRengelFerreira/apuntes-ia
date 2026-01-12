
$$
\mathcal{L}^\text´ = \mathcal{L} + \sum_{j=1}^n |\beta_j
|
$$
La técnica de lasso va de calcular el valor absoluto de los pesos. Lo que logra es llevar los pesos a 0. Esto lo logra haciendo que el modelo entienda que puede seguir bajando en el descenso de gradiente.


![[Pasted image 20260110165129.png]]
Lasso lleva a cero no por el signo, sino porque su **pendiente no se debilita** al acercarse al cero. Empuja hasta el final.

Como Ridge, tambien maneja la multicolinealidad.