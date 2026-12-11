# Reconocimiento de dígitos manuscritos

[![Abrir en Google Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Andrescolonia/digits-ml/blob/main/digits.ipynb)

Comparo modelos que reconocen dígitos a partir de imágenes de 8 × 8 y exploro qué grupos aparecen cuando se usan los mismos píxeles sin etiquetas. El [notebook](digits.ipynb) incluye la validación, las matrices, ejemplos de errores y los centroides de K-Means.

## Resultados

La **SVM RBF** se eligió por F1 macro en cinco pliegues sobre las 3.823 imágenes de entrenamiento. Estos son los resultados en las 1.797 imágenes de la prueba oficial, escritas por 13 personas distintas de las que aportaron las imágenes de entrenamiento.

| Modelo | Accuracy | F1 macro | Aciertos |
| --- | ---: | ---: | ---: |
| **SVM RBF** | **97,94%** | **0,9793** | **1.760** |
| Bosque aleatorio | 96,77% | 0,9677 | 1.739 |
| Árbol de decisión | 85,03% | 0,8504 | 1.528 |
| Clase mayoritaria | 10,13% | 0,0184 | 182 |

El error más frecuente de la SVM fue confundir un **7** con un **9**. Por su parte, K-Means obtuvo **ARI 0,6646** y **AMI 0,7461**. Las etiquetas se usaron al final para medir cuánto coincidían los grupos con los dígitos reales.

## Ejecutar

En **Google Colab**, abre el botón de arriba y selecciona **Entorno de ejecución → Ejecutar todo**. El notebook se ejecuta en CPU y descarga Optdigits de UCI la primera vez.

En local, desde la raíz del repositorio:

```bash
python -m pip install -r requirements.txt jupyterlab
python -m jupyter lab digits.ipynb
```

La ejecución guardada usa Python 3.12 y scikit-learn 1.7.2. El notebook imprime las versiones utilizadas.

## Datos

Optdigits representa dígitos aislados y normalizados en una cuadrícula de 8 × 8. Los resultados corresponden a esas condiciones. Datos de Alpaydin y Kaynak (1998). [UCI Machine Learning Repository](https://doi.org/10.24432/C50P49) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
