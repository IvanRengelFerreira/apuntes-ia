El descenso de gradiente es la solución para aprender los pesos de los datos que tenemos. En un inicio nace de una aleatoriedad y de  ahí usamos el descenso de gradiente para minimizar la función de perdida. 

![[Pasted image 20260109201919.png]]

En si el descenso de gradiente es un algoritmo iterativo que mueve el peso en contra de la pendiente para así ir ajustándolo a  el valor mínimo que  necesita tener.

$$
\beta = \beta - \alpha\nabla_\theta \mathcal{L}(\beta)
$$
$$ \alpha = \text{Tasa de aprendizaje} $$ La derivada  es negativa debido a que tenemos que ir en contra de la pendiente, si fuera positiva subiríamos la pendiente.
La tasa de aprendizaje nos va a indicar que tan grande es el salto que da el peso.

- Si es muy grande, puede dar un paso muy grande y pasarse el valle
- Si es muy pequeño, puede tardar mucho en llegar al valle.

