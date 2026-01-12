- **Aprendizaje Supervisado (Supervised Learning):** Rama del ML donde el algoritmo aprende a partir de un conjunto de ejemplos que incluyen las "respuestas correctas" o etiquetas. Su objetivo es mapear las entradas a estas salidas conocidas.
    
- **Regresión:** Tipo de problema supervisado donde la variable que queremos predecir es un valor numérico continuo (ej. el precio de una casa o la temperatura).
    
- **Clasificación:** Tipo de problema supervisado donde la salida es una categoría o etiqueta discreta (ej. "spam" o "no spam").
    
- **Función de Pérdida (Loss Function):** Fórmula matemática, como el Error Cuadrático Medio (MSE), que mide la discrepancia entre las predicciones del modelo y los valores reales. Nuestro objetivo es minimizar este valor.
    
- **Ingeniería de Características (Feature Engineering):** Proceso de transformar los datos brutos (como píxeles) en variables significativas (como ángulos) que facilitan el aprendizaje del modelo.
    
- **Sobreajuste (Overfitting):** Fenómeno donde el modelo "memoriza" los datos de entrenamiento (incluyendo el ruido) en lugar de aprender el patrón general, lo que provoca un mal rendimiento con datos nuevos.
    
- **Subajuste (Underfitting):** Ocurre cuando el modelo es demasiado simple para capturar la estructura subyacente de los datos, fallando tanto en entrenamiento como en prueba.
    
- **Conjunto de Validación:** Subconjunto de datos reservado específicamente para comparar diferentes modelos o ajustar hiperparámetros, evitando así "contaminar" el conjunto de prueba final.
    
- **Regularización:** Técnica utilizada para combatir el sobreajuste. Consiste en añadir un término de "penalización" a la función de error que castiga los modelos con pesos ($w$) demasiado grandes, forzando al modelo a ser más simple y estable.
    
- **Hiperparámetros:** Configuraciones del modelo (como el grado del polinomio o la fuerza de la regularización) que el ingeniero debe definir _antes_ de comenzar el entrenamiento.
- **Clasificación Binaria:** Es un tipo de problema donde el objetivo es predecir una etiqueta elegida entre dos opciones posibles (como "Sobrevive" vs. "No Sobrevive", o "Fraude" vs. "Legal") 
    
- **Regresión Logística:** A pesar de llevar la palabra "Regresión" en su nombre, es un algoritmo de **clasificación**. Se llama así porque estima la probabilidad (un número entre 0 y 1) de que un evento pertenezca a una clase 
    
- **Precisión (Accuracy):** Es la métrica básica para medir el rendimiento en clasificación. Se calcula como la proporción de respuestas correctas dividido por el total de casos. Es útil, pero engañosa si las clases están desbalanceadas.
    
- **Ingeniería de Características (Feature Engineering):** El arte de usar el conocimiento humano para crear nuevas variables que ayuden al modelo. Por ejemplo, sumar "Padres" y "Hermanos" para crear la variable "Tamaño de Familia"
    
- **Imputación:** Es el proceso de rellenar los huecos vacíos (valores faltantes o `NaN`) en los datos. Para datos numéricos sesgados, se recomienda usar la **mediana** en lugar de la media para evitar distorsiones por valores extremos .
    
- **Codificación Categórica (One-Hot Encoding):** Técnica para transformar palabras (como "Rojo", "Verde") en números que la máquina entienda. Convierte una categoría en varias columnas binarias de ceros y unos .
    
- **Estandarización:** Es el proceso de ajustar la escala de los números (ej. edad, precio) para que tengan una media de 0 y una desviación aproximada de 1. Esto evita que las variables con números grandes dominen injustamente al modelo.
    
- **Validación Cruzada (K-Fold):** Método robusto de evaluación que divide los datos en $K$ partes (pliegues). El modelo se entrena y prueba $K$ veces rotando los grupos, promediando los resultados para reducir el factor suerte .
    
- **Validación Cruzada Anidada (Nested CV):** Una técnica avanzada que usa dos bucles: uno interno para elegir los mejores parámetros del modelo y otro externo para medir su rendimiento real. Garantiza una estimación totalmente imparcial (sin sesgo) .

- **Datos Desequilibrados (Imbalanced Data):** Situación donde una clase (ej. "Sanos") supera masivamente a la otra (ej. "Enfermos"), haciendo que los modelos tradicionales ignoren a la minoría .
    
- **Matriz de Confusión:** Tabla que desglosa los aciertos y errores en 4 tipos: Verdaderos Positivos, Verdaderos Negativos, Falsos Positivos y Falsos Negativos .
    
- **Paradoja de la Exactitud (Accuracy):** Métrica engañosa en datos desequilibrados. Un modelo puede tener 99% de exactitud simplemente prediciendo siempre la clase mayoritaria, siendo totalmente inútil.
    
- **Sensibilidad (Recall):** Métrica vital en medicina/seguridad. Mide qué porcentaje de los casos positivos reales (enfermos) fuimos capaces de detectar .
    
- **Precisión:** Mide qué porcentaje de nuestras alertas positivas fueron reales. (¿Cuántas veces gritamos "lobo" y era verdad?) .
    
- **F1-Score:** La media armónica entre Precisión y Recall. Útil cuando necesitas un solo número para comparar modelos.
    
- **Curva ROC y AUC:** Gráfico que muestra el rendimiento del modelo en _todos_ los umbrales posibles. Un AUC de 0.5 es azar; 1.0 es perfecto .
    
- **SMOTE:** Técnica que crea datos sintéticos nuevos interpolando entre ejemplos de la clase minoritaria para equilibrar el dataset .
    
- **Ponderación de Clases (Class Weighting):** Técnica que penaliza más al modelo por equivocarse en la clase minoritaria, obligándolo a prestarle atención sin inventar datos .
    
- **Aprendizaje Sensible al Costo:** Estrategia que asigna un "precio" diferente a cada tipo de error (ej. un Falso Negativo cuesta 100 veces más que un Falso Positivo) .

### 1. Modelos Fundamentales

- **Regresión Lineal:** Modelo que busca ajustar una línea (o hiperplano) recta a los datos para predecir un valor continuo. Combina las características linealmente: $y = \beta^T x$ 1.
    
- **Regresión Logística:** A pesar de su nombre, es un **clasificador**. Estima la probabilidad de que una instancia pertenezca a una clase (0 o 1) usando la función sigmoide 2.
    
- **Función Sigmoide ($\sigma$):** Función matemática que comprime cualquier valor real (desde $-\infty$ a $+\infty$) al rango $(0, 1)$, permitiendo interpretar la salida como una probabilidad3333.
    

### 2. Funciones de Pérdida (Loss Functions)

- **Error Cuadrático Medio (MSE):** Función de pérdida estándar para **regresión**. Calcula el promedio de las diferencias al cuadrado entre la predicción y el valor real 4.
    
- **Entropía Cruzada Binaria (Binary Cross-Entropy):** Función de pérdida estándar para **clasificación binaria**. Mide la disimilitud entre la etiqueta real y la probabilidad predicha por el modelo 5.
    

### 3. Optimización (Cómo aprende el modelo)

- **Descenso de Gradiente (Gradient Descent):** Algoritmo iterativo para encontrar los pesos óptimos que minimizan la función de pérdida. Se mueve en la dirección opuesta al gradiente 6666.
    
- **Tasa de Aprendizaje ($\alpha$ / Learning Rate):** Hiperparámetro que determina el tamaño del paso que da el algoritmo de descenso de gradiente en cada iteración 7.
    
- **Gradiente ($\nabla$):** Vector de derivadas parciales que indica la dirección en la que la función de error crece más rápido8.
    

### 4. Regularización (Controlando la complejidad)

- **Ridge (L2):** Técnica de regularización que suma el **cuadrado** de los pesos a la función de pérdida ($\beta^2$). Reduce los coeficientes hacia cero, ayudando con la multicolinealidad, pero no los anula 9999.
    
- **Lasso (L1):** Técnica de regularización que suma el **valor absoluto** de los pesos ($|\beta|$). Puede llevar coeficientes exactamente a cero, actuando como selección de características 10101010.
    
- **ElasticNet:** Combinación lineal de L1 y L2. Útil cuando hay características correlacionadas en grupos o más características que muestras 11111111.
    
- **Lambda ($\lambda$):** Hiperparámetro que controla la fuerza de la penalización en la regularización 12.
    

### 5. Árboles de Decisión (Lógica)

- **Decision Tree:** Modelo que divide los datos recursivamente basándose en reglas de características (ej. "$Edad < 30$"). Se usa tanto para clasificación como regresión 13.
    
- **Entropía:** Medida de impureza o desorden en un conjunto de datos. Es máxima cuando las clases están mezcladas 50/50 y cero cuando el grupo es puro 14.
    
- **Ganancia de Información (IG):** Métrica utilizada para decidir el mejor corte (split) en un árbol. Representa cuánto se reduce la entropía al dividir los datos por una característica específica15151515.
    
- **Impureza de Gini:** Otra métrica de impureza usada por el algoritmo CART, alternativa a la entropía16.
    
- **Profundidad:** Número máximo de niveles del árbol. Un árbol muy profundo tiende al sobreajuste; uno muy superficial, al subajuste 17.
    

### 6. Ensembles (Trabajo en Equipo)

- **Ensemble:** Estrategia que combina múltiples modelos base para mejorar el rendimiento general, reduciendo sesgo y varianza18181818.
    
- **Bagging (Bootstrap Aggregating):** Técnica que entrena modelos en paralelo con subconjuntos aleatorios de datos (con reemplazo) y promedia sus resultados. Reduce la **varianza** (ej. Random Forest) 19.
    
- **Boosting:** Técnica secuencial donde cada modelo intenta corregir los errores del anterior. Reduce el **sesgo** y la varianza (ej. AdaBoost, XGBoost) 20.
    
- **Stacking:** Técnica que usa un "Meta-Learner" para aprender a combinar las predicciones de varios modelos base diferentes 21.
    
- **Random Forest:** Ensemble de tipo Bagging formado por muchos árboles de decisión. Usa aleatoriedad en los datos y en la selección de características para descorrelacionar los árboles 22.
    
- **XGBoost:** Algoritmo avanzado de Gradient Boosting. Destaca por su velocidad, manejo de valores nulos y regularización integrada 23.
    

### 7. Interpretabilidad

- **Modelo Interpretable ("Caja Blanca"):** Modelos donde se puede entender directamente la relación entre entrada y salida (ej. Regresión Lineal, Árboles simples) mediante coeficientes o reglas 24.
    
- **Modelo "Caja Negra":** Modelos complejos (como Ensembles) que ofrecen alto rendimiento pero ocultan las interacciones internas, dificultando explicar por qué toman una decisión específica 25.
    
- **Importancia de Características:** Métrica que nos dice qué variables influyeron más en la predicción de un ensemble, aunque no explique "cómo" influyeron26