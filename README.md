# Fundamentals of Machine Learning: Labs & Challenges

Coursework from **IBIO 2340 – Fundamentos de Machine Learning** (Universidad de los Andes, 2026-2), built in Python on Google Colab. The notebooks go from numerical foundations (NumPy, optimization, gradient descent) to regression, classification, neural networks and CNNs.

All work was done in a team of 3. Notebooks are in Spanish.

## Challenges

| Project | Summary | Key results |
|---|---|---|
| [Hadron therapy beam classification](retos/reto2-hadronterapia/reto2_hadronterapia.ipynb) | TensorFlow/Keras neural network classifying 10,700 detector events as hadron or gamma ray. 9 configurations compared (scalers incl. Yeo-Johnson, 1–4 hidden layers, SGD/Adam/AdamW, ReLU/GELU/Swish, BatchNorm, Dropout), final model picked with stratified 5-fold cross-validation. | Precision 0.87 · F1 0.83 · ROC-AUC 0.92 · rejects 88.35% of gamma events |
| [Nurse scheduling optimization](retos/reto1-turnos-enfermeria/reto1_turnos_enfermeria.ipynb) | Integer linear program minimizing weekly payroll for an emergency department under 5-on/2-off shift rules, solved with `scipy.optimize` and proven optimal by exhaustive enumeration and an analytical argument. Includes shadow-price sensitivity analysis. | $8,080/week with 6 nurses · 96.7% utilization · naive rounding fails in 65.7% of near-feasible cases vs. 0.1% for the proposed recovery |

## Labs

| # | Topic | Notebook |
|---|---|---|
| 01 | NumPy fundamentals | [lab01_numpy](labs/01-numpy/lab01_numpy.ipynb) |
| 02 | Visualization with Matplotlib | [lab02_matplotlib](labs/02-matplotlib/lab02_matplotlib.ipynb) |
| 03 | Data handling with Pandas | [lab03_pandas](labs/03-pandas/lab03_pandas.ipynb) |
| 04 | Algorithmic thinking | [lab04_pensamiento_algoritmico](labs/04-pensamiento-algoritmico/lab04_pensamiento_algoritmico.ipynb) |
| 05 | Introduction to optimization | [lab05_optimizacion](labs/05-optimizacion/lab05_optimizacion.ipynb) |
| 06 | Gradient descent | [lab06_descenso_gradiente](labs/06-descenso-gradiente/lab06_descenso_gradiente.ipynb) |
| 08 | Gradient descent vs. Newton's method | [lab08_newton](labs/08-metodo-newton/lab08_newton.ipynb) |
| 09 | Linear regression | [lab09_regresion_lineal](labs/09-regresion-lineal/lab09_regresion_lineal.ipynb) |
| 10 | Regularized regression | [lab10_regularizacion](labs/10-regularizacion/lab10_regularizacion.ipynb) |
| 11 | Logistic regression classification | [lab11_regresion_logistica](labs/11-regresion-logistica/lab11_regresion_logistica.ipynb) |
| 12 | Artificial neural networks | [lab12_redes_neuronales](labs/12-redes-neuronales/lab12_redes_neuronales.ipynb) |
| 14 | Feature extraction | [lab14_extraccion_caracteristicas](labs/14-extraccion-caracteristicas/lab14_extraccion_caracteristicas.ipynb) |
| 15 | Convolutional neural networks | [lab15_cnn](labs/15-cnn/lab15_cnn.ipynb) |

## Stack

Python · NumPy · Pandas · Matplotlib · SciPy · Scikit-learn · TensorFlow / Keras · Google Colab

## Notes

- Course datasets are not included; the notebooks keep their saved outputs so results can be read without re-running them.
- Author: [Daniel Fandiño Bohórquez](https://github.com/Danielnoesta)
