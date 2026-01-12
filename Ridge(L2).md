$$
\mathcal{L}^\text´ = \mathcal{L} + \lambda \sum_{j=i}^{n} \beta_j ^2
$$
La técnica  ridge lo que nos ayuda es a penalizar los pesos según que tan grandes sea, por eso mismo ==se elevan al cuadrado== porque crecen mucho. Por lo tanto la nueva función de perdida dará valores mas altos y así el modelo entenderá ajustarse a pesos mas bajos.

- Los coeficientes nunca llegan a ser cero, solo los acerca.
- Genial para multicolinealidad