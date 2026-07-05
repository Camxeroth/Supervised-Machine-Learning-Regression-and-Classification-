# Especialización en Machine Learning — Cuadernos de Laboratorio

*Una colección estructurada de cuadernos de laboratorio (prácticos y no evaluados) que cubre aprendizaje supervisado, regresión logística, regularización y los fundamentos de redes neuronales.*

<p align="center">
  <img src="https://img.shields.io/badge/Lenguaje-Python_3.7-blue.svg" alt="Python">
  <img src="https://img.shields.io/badge/Librer%C3%ADas-NumPy_%7C_Matplotlib_%7C_scikit--learn-informational.svg" alt="Librerías">
  <img src="https://img.shields.io/badge/Estado-Completado-brightgreen.svg" alt="Estado">
</p>

---

## Descripción General

Este repositorio contiene un conjunto curado de cuadernos Jupyter desarrollados como parte de la **Especialización en Machine Learning** (DeepLearning.AI / Stanford Online, impartida por Andrew Ng). Cada cuaderno aísla un concepto puntual —desde el cómputo vectorizado hasta el descenso de gradiente, la clasificación, la regularización y los componentes básicos de las redes neuronales— combinando una breve exposición teórica con una implementación práctica.

Los cuadernos están organizados según la estructura **Curso → Semana → Laboratorio**, siguiendo el plan de estudios original:

- **Curso 1 — Aprendizaje Automático Supervisado: Regresión y Clasificación**
- **Curso 2 — Algoritmos de Aprendizaje Avanzados** *(redes neuronales)*

---

## Estructura del Repositorio

```
.
├── Curso 1 — Aprendizaje Supervisado
│   ├── Semana 1 — Introducción al Machine Learning
│   │   └── Lab04_Gradient_Descent
│   │
│   ├── Semana 2 — Regresión con Múltiples Variables
│   │   ├── Lab01_Python_Numpy_Vectorization
│   │   ├── Lab02_Multiple_Variable
│   │   ├── Lab03_Feature_Scaling_and_Learning_Rate
│   │   ├── Lab04_FeatEng_PolyReg
│   │   └── Lab05_Sklearn_GD
│   │
│   └── Semana 3 — Clasificación
│       ├── Lab01_Classification
│       ├── Lab02_Sigmoid_Function
│       ├── Lab03_Decision_Boundary
│       ├── Lab04_LogisticLoss
│       ├── Lab05_Cost_Function
│       ├── Lab06_Gradient_Descent
│       ├── Lab07_Scikit_Learn
│       ├── Lab08_Overfitting
│       └── Lab09_Regularization
│
└── Curso 2 — Algoritmos de Aprendizaje Avanzados
    └── Semana 1 — Redes Neuronales
        └── Lab01_Neurons_and_Layers

```

---

## Contenido

### Curso 1 · Semana 1 — Fundamentos

| Cuaderno | Tema |
|---|---|
| `Lab04_Gradient_Descent` | Implementación del descenso de gradiente por lotes para regresión lineal univariada; comportamiento de convergencia y sensibilidad a la tasa de aprendizaje. |

### Curso 1 · Semana 2 — Regresión Multivariada

| Cuaderno | Tema |
|---|---|
| `Lab01_Python_Numpy_Vectorization` | Operaciones vectorizadas con NumPy; comparación de rendimiento frente a bucles explícitos. |
| `Lab02_Multiple_Variable` | Regresión lineal con múltiples características; cómputo vectorizado del costo y del gradiente. |
| `Lab03_Feature_Scaling_and_Learning_Rate` | Normalización z-score y su efecto sobre la convergencia del descenso de gradiente. |
| `Lab04_FeatEng_PolyReg` | Ingeniería de características y regresión polinómica para modelar relaciones no lineales. |
| `Lab05_Sklearn_GD` | Regresión lineal mediante `SGDRegressor` de `scikit-learn`, comparada con una implementación propia. |

### Curso 1 · Semana 3 — Clasificación y Regularización

| Cuaderno | Tema |
|---|---|
| `Lab01_Classification` | Motivación de la clasificación; limitaciones de la regresión lineal sobre variables categóricas. |
| `Lab02_Sigmoid_Function` | La función sigmoide y su papel en el mapeo de salidas lineales a probabilidades. |
| `Lab03_Decision_Boundary` | Visualización e interpretación de la frontera de decisión de un modelo logístico. |
| `Lab04_LogisticLoss` | Derivación de la función de pérdida logística y sus ventajas frente al error cuadrático. |
| `Lab05_Cost_Function` | Implementación vectorizada de la función de costo para regresión logística. |
| `Lab06_Gradient_Descent` | Descenso de gradiente aplicado a regresión logística, incluyendo la derivación del gradiente correspondiente. |
| `Lab07_Scikit_Learn` | Regresión logística mediante `scikit-learn`. |
| `Lab08_Overfitting` | Exploración interactiva del subajuste y el sobreajuste según la complejidad del modelo. |
| `Lab09_Regularization` | Regularización L2 aplicada tanto a regresión lineal como logística para controlar el sobreajuste. |

### Curso 2 · Semana 1 — Fundamentos de Redes Neuronales

| Cuaderno | Tema |
|---|---|
| `Lab01_Neurons_and_Layers` | Componentes básicos de una red neuronal: neuronas individuales, capas densas y su relación con la regresión lineal/logística. |

---

## Conceptos Clave Abordados

- Álgebra lineal vectorizada con NumPy
- Funciones de costo: error cuadrático y pérdida logística
- Descenso de gradiente por lotes (derivación e implementación)
- Escalamiento de características, ingeniería de características y regresión polinómica
- Activación sigmoide y clasificación probabilística
- Fronteras de decisión en modelos de clasificación
- Compromiso sesgo–varianza: subajuste y sobreajuste
- Regularización L2 (ridge)
- Implementación de modelos con `scikit-learn`
- Neuronas y capas densas como base de las redes neuronales

---

## Requisitos

```bash
python >= 3.7
numpy
matplotlib
scikit-learn
ipywidgets
```

La mayoría de los cuadernos dependen además de utilidades auxiliares de graficación (`lab_utils_common.py`, `plt_overfit.py`, `plt_logistic_loss.py`, entre otras) proporcionadas junto con el material original del curso.

---

## Uso

Clonar el repositorio e iniciar Jupyter:

```bash
git clone https://github.com/<tu-usuario>/<nombre-repo>.git
cd <nombre-repo>
jupyter notebook
```

Cada cuaderno es autocontenido y puede ejecutarse de forma independiente, siempre que sus scripts auxiliares y los recursos de la carpeta `images/` estén presentes en el mismo directorio.

---

## Agradecimientos

Estos cuadernos derivan de la **Especialización en Machine Learning**, creada por **Andrew Ng** e impartida a través de **DeepLearning.AI** y **Stanford Online** en Coursera. Se comparten aquí exclusivamente con fines de estudio personal y de portafolio.

---

## Licencia

Este repositorio tiene fines educativos. El material del curso permanece bajo propiedad de DeepLearning.AI / Stanford Online; el código de las soluciones refleja el trabajo individual del curso.
