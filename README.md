# Challenge Telecom X — Parte 2: Predicción de Churn

## Descripción del proyecto

Este proyecto forma parte del Challenge de Telecom X y tiene como objetivo predecir la cancelación de clientes (**churn**) utilizando técnicas de machine learning.

A partir de un dataset de 7.043 clientes, se entrenaron y evaluaron modelos de clasificación para identificar qué clientes tienen mayor probabilidad de abandonar el servicio, permitiendo al negocio tomar acciones de retención de forma proactiva.

### Objetivos

- Preparar los datos para el modelado (tratamiento, codificación, normalización)
- Realizar análisis de correlación y selección de variables
- Entrenar y comparar modelos de clasificación
- Evaluar el rendimiento con métricas apropiadas para datos desbalanceados
- Interpretar la importancia de variables
- Generar conclusiones estratégicas para el negocio

---

## Tecnologías utilizadas

| Librería | Uso |
|---|---|
| `pandas` | Manipulación y análisis de datos |
| `scikit-learn` | Modelos de ML, métricas y preprocesamiento |
| `plotly` | Visualizaciones interactivas |
| `matplotlib` | Gráfico de importancia de variables |

**Modelos entrenados:**
- `DummyClassifier` — Baseline
- `DecisionTreeClassifier` — Árbol de decisión
- `RandomForestClassifier` + `GridSearchCV` — Modelo final

---

## Resultados del modelo

El dataset presenta un desbalance moderado: **73.5% no-churn / 26.5% churn**. Por esta razón se priorizó el **Recall** como métrica principal, ya que es más costoso no detectar un cliente que se va que generar una falsa alarma.

### Comparación de modelos (conjunto de validación)

| Modelo | Accuracy | Recall Churn | F1 Churn | ROC-AUC |
|---|---|---|---|---|
| Baseline | 0.73 | 0.00 | 0.00 | — |
| Árbol de Decisión | 0.78 | 0.75 | 0.64 | 0.8478 |
| Random Forest | 0.76 | 0.81 | 0.65 | 0.8667 |

### Resultado final en Test — Random Forest

| Métrica | Valor |
|---|---|
| Accuracy | 0.72 |
| Recall Churn | 0.79 |
| F1 Churn | 0.60 |
| ROC-AUC | 0.8330 |

De 280 clientes que cancelaron en el conjunto de test, el modelo detectó correctamente **221 (79%)**.

### Matriz de confusión (Test)

|  | Predicho: No Churn | Predicho: Churn |
|---|---|---|
| **Real: No Churn** | 542 ✅ | 235 ❌ |
| **Real: Churn** | 59 ❌ | 221 ✅ |

---

## Principales factores de cancelación

Según el análisis de correlación e importancia de variables del modelo:

1. **Tipo de contrato mes a mes** — Mayor correlación con churn (0.40). Sin compromiso de permanencia, la barrera de salida es mínima.
2. **Tenure (antigüedad)** — Los clientes nuevos cancelan más. Los primeros meses son el período de mayor riesgo.
3. **Servicio de Internet Fiber optic** — Correlación positiva con churn (0.31).
4. **Método de pago Electronic check** — Asociado a mayor probabilidad de cancelación (0.30).
5. **Costo mensual elevado** — A mayor cargo mensual, mayor riesgo de cancelación.

---

## Estructura del repositorio

```
├── 13_challenge_parte_2.ipynb   # Notebook principal
├── 13_challenge_2.csv           # Dataset procesado
└── README.md                    # Este archivo
