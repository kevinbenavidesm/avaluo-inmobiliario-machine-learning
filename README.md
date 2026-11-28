# avaluo-inmobiliario-machine-learning
Predicción de avalúos inmobiliarios en Colombia mediante Python, análisis de datos y modelos de Machine Learning.
# Modelación predictiva del valor de avalúo de inmuebles en Colombia

**Proyecto de analítica de datos y Machine Learning | Universidad de Antioquia**

## Descripción

Este proyecto desarrolla un modelo de aprendizaje automático para estimar el valor de avalúo de inmuebles residenciales en Colombia, a partir de sus características físicas, socioeconómicas y territoriales.

La investigación aborda la valoración inmobiliaria como un problema que trasciende la predicción estadística, considerando sus implicaciones para la tributación local, la planeación urbana y la equidad territorial.

## Objetivo

Construir y evaluar modelos predictivos capaces de estimar el valor de avalúo de inmuebles, identificando los factores con mayor capacidad explicativa y examinando las limitaciones de los resultados desde una perspectiva de política pública.

## Metodología

El desarrollo del proyecto comprendió las siguientes etapas:

1. Auditoría y diagnóstico de calidad de los datos.
2. Análisis exploratorio y estadística descriptiva.
3. Limpieza, normalización y transformación de variables.
4. Ingeniería de características (*Feature Engineering*).
5. Construcción de variables espaciales mediante distancias geográficas.
6. Entrenamiento y comparación de modelos de regresión.
7. Validación cruzada y evaluación del desempeño predictivo.
8. Selección del modelo final y generación de predicciones.

## Tecnologías y herramientas

- Python
- Pandas y NumPy
- Matplotlib y Seaborn
- Scikit-learn
- Jupyter Notebook
- Machine Learning
- Análisis exploratorio de datos (EDA)

## Modelos evaluados

Se compararon cinco enfoques:

- Dummy Regressor
- Regresión Ridge
- Árbol de decisión
- Random Forest
- Gradient Boosting

El modelo seleccionado fue Random Forest, compuesto por 200 árboles de decisión.

## Resultados principales

- R²: 0.683 en validación cruzada.
- MAPE: 24.5% en la evaluación final reportada.
- El estrato socioeconómico representó aproximadamente el 34% de la importancia de las variables del modelo.
- Se generaron predicciones para 5.385 inmuebles del conjunto de testeo.

## Reflexión desde la política pública

Los resultados permiten examinar cómo las características socioeconómicas y territoriales se relacionan con la valoración inmobiliaria en Colombia.

Uno de los hallazgos más relevantes es la importancia del estrato socioeconómico en la capacidad predictiva del modelo. Esto plantea interrogantes sobre la relación entre los mecanismos de valoración catastral, la desigualdad territorial y la distribución de las cargas tributarias.

El proyecto también identifica diferencias importantes en los errores de predicción entre segmentos socioeconómicos, lo que evidencia la necesidad de considerar criterios de equidad y precisión antes de utilizar modelos predictivos en decisiones públicas.

## Estructura del repositorio

- `1000065824_Kevin_Benavides_Molina_Trabajo_final_Analitica.ipynb`: desarrollo del análisis y modelamiento.
- `documento_explicativo.pdf`: documentación metodológica y discusión de resultados.
- `base_evaluada.csv`: archivo de entrega de predicciones.

## Autor

**Kevin Santiago Benavides Molina**

Estudiante de Ciencia Política  
Facultad de Derecho y Ciencias Políticas  
Universidad de Antioquia

---

*Proyecto académico desarrollado en el marco del curso Analítica de Datos y Machine Learning.*
