# Fundamentos de Machine Learning: laboratorios y retos

Trabajos del curso **IBIO 2340 – Fundamentos de Machine Learning** (Universidad de los Andes, 2026-2), desarrollados en Python sobre Google Colab. Los notebooks van desde las bases numéricas (NumPy, optimización, descenso de gradiente) hasta regresión, clasificación, redes neuronales y CNN.

Todo el trabajo se hizo en un equipo de 3 personas.

## Retos

| Proyecto | Resumen | Resultados clave |
|---|---|---|
| [Clasificación de haces en hadronterapia](retos/reto2-hadronterapia/reto2_hadronterapia.ipynb) | Red neuronal en TensorFlow/Keras que clasifica 10,700 eventos de detector como hadrón o rayo gamma. Se compararon 9 configuraciones (escaladores incl. Yeo-Johnson, 1 a 4 capas ocultas, SGD/Adam/AdamW, ReLU/GELU/Swish, BatchNorm, Dropout) y el modelo final se eligió con validación cruzada estratificada de 5 particiones. | Precision 0.87 · F1 0.83 · ROC-AUC 0.92 · rechaza el 88.35% de los rayos gamma |
| [Programación óptima de turnos de enfermería](retos/reto1-turnos-enfermeria/reto1_turnos_enfermeria.ipynb) | Programa lineal entero que minimiza la nómina semanal de Urgencias con turnos de 5 días de trabajo y 2 de descanso consecutivos, resuelto con `scipy.optimize` y con optimalidad demostrada por enumeración exhaustiva y un argumento analítico. Incluye análisis de sensibilidad con precios sombra. | $8,080/semana con 6 enfermeras · 96.7% de utilización · el redondeo ingenuo falla en el 65.7% de los puntos casi factibles frente al 0.1% del método propuesto |

## Laboratorios

| # | Tema | Notebook |
|---|---|---|
| 01 | Fundamentos de NumPy | [lab01_numpy](labs/01-numpy/lab01_numpy.ipynb) |
| 02 | Visualización con Matplotlib | [lab02_matplotlib](labs/02-matplotlib/lab02_matplotlib.ipynb) |
| 03 | Manejo de datos con Pandas | [lab03_pandas](labs/03-pandas/lab03_pandas.ipynb) |
| 04 | Pensamiento algorítmico | [lab04_pensamiento_algoritmico](labs/04-pensamiento-algoritmico/lab04_pensamiento_algoritmico.ipynb) |
| 05 | Introducción a la optimización | [lab05_optimizacion](labs/05-optimizacion/lab05_optimizacion.ipynb) |
| 06 | Descenso de gradiente | [lab06_descenso_gradiente](labs/06-descenso-gradiente/lab06_descenso_gradiente.ipynb) |
| 08 | Descenso de gradiente y método de Newton | [lab08_newton](labs/08-metodo-newton/lab08_newton.ipynb) |
| 09 | Regresión lineal | [lab09_regresion_lineal](labs/09-regresion-lineal/lab09_regresion_lineal.ipynb) |
| 10 | Regresión lineal regularizada | [lab10_regularizacion](labs/10-regularizacion/lab10_regularizacion.ipynb) |
| 11 | Clasificación por regresión logística | [lab11_regresion_logistica](labs/11-regresion-logistica/lab11_regresion_logistica.ipynb) |
| 12 | Redes neuronales artificiales | [lab12_redes_neuronales](labs/12-redes-neuronales/lab12_redes_neuronales.ipynb) |
| 14 | Extracción de características | [lab14_extraccion_caracteristicas](labs/14-extraccion-caracteristicas/lab14_extraccion_caracteristicas.ipynb) |
| 15 | Redes neuronales convolucionales y transfer learning (MobileNetV2) | [lab15_cnn](labs/15-cnn/lab15_cnn.ipynb) |

## Tecnologías

Python · NumPy · Pandas · Matplotlib · SciPy · Scikit-learn · TensorFlow / Keras · Google Colab

## Notas

- No se incluyen los datasets del curso; los notebooks conservan sus resultados guardados, así que se pueden leer sin ejecutarlos.
- Autor: [Daniel Fandiño Bohórquez](https://github.com/Danielnoesta)
