# deepev1

<p align="center">
  <img src="assets/logo.svg" alt="Logo de la aplicación" width="110" />
</p>

[![Python](https://img.shields.io/badge/Python-3776ab?style=for-the-badge&labelColor=1e3a8a&logo=python&logoColor=white)](https://github.com/barriagada666-collab) [![Jupyter](https://img.shields.io/badge/Jupyter-f37626?style=for-the-badge&labelColor=7f1d1d&logo=jupyter&logoColor=white)](https://github.com/barriagada666-collab)

Cuaderno de evaluación de **Deep Learning**: clasificación de imágenes de moda con una red neuronal tipo **Perceptrón Multicapa (MLP)**.

## Objetivo

Entrenar y evaluar un modelo capaz de identificar prendas de vestir a partir de imágenes en escala de grises del dataset **Fashion-MNIST** (Zalando Research):

- 60.000 imágenes de entrenamiento y 10.000 de prueba.
- Imágenes de 28×28 píxeles en escala de grises (784 valores por imagen).
- 10 clases: camiseta, pantalón, suéter, vestido, abrigo, sandalia, camisa, zapatilla, bolso y botín.

## Stack

- **TensorFlow / Keras** para definir y entrenar el MLP (capas densas, activaciones, optimizadores y métricas).
- NumPy, Pandas y librerías de visualización para carga y análisis.
- Ejecución prevista en **Google Colab** (el cuaderno incluye el badge "Open In Colab").

## Ejecución

Abrir el cuaderno directamente en Colab:

[![Open in Colab](https://img.shields.io/badge/Open%20in-Colab-f9ab00?style=for-the-badge&labelColor=78350f&logo=googlecolab&logoColor=white)](https://colab.research.google.com/github/barriagada666-collab/deepev1/blob/main/evaluacion_1_deep_learning.ipynb)

También se puede ejecutar localmente con Jupyter y TensorFlow instalados:

```bash
pip install tensorflow jupyter
jupyter notebook evaluacion_1_deep_learning.ipynb
```

## Estructura

```
evaluacion_1_deep_learning.ipynb  Cuaderno único: introducción, dataset, modelo, entrenamiento y evaluación
README.md                          Esta documentación
```

El cuaderno pesa aproximadamente 3,5 MB, por lo que Colab es la opción más cómoda.
