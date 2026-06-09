# Pipeline de Evaluación, Auditoría e Impacto Operativo

**Proyecto final — Aprendizaje Máquina aplicado a Detección de Intrusos**  
Licenciatura en Ingeniería de Ciberseguridad e Infraestructura de Cómputo  
Universidad Veracruzana — Facultad de Estadística e Informática

---

## Integrantes

- Oscar Arturo Ayala Morales  
- Hugo Peralta Galván  
- Diego Uriel Valerio Mora  
- William de Jesús Carmona Chi  
- Fernando Guzmán Contreras  

---

## Descripción

Pipeline completo de machine learning para clasificación binaria de sesiones de red como normales o intrusiones. Se comparan dos enfoques operativos:

| Modelo               | Rol operativo      | Criterio principal               |
|----------------------|--------------------|----------------------------------|
| Gaussian Naive Bayes | Modelo escudo      | Maximizar Recall / Sensibilidad  |
| Random Forest        | Modelo balanceado  | Optimizar F1-score y Precisión   |

---

## Dataset

**Cybersecurity Intrusion Detection Dataset**  
Fuente: [Kaggle — Kumar, D. N. (2024)](https://www.kaggle.com/datasets/dnkumars/cybersecurity-intrusion-detection-dataset)

- 9,537 sesiones de red  
- Variable objetivo: `attack_detected` (0 = normal, 1 = intrusión)  
- Proporción de ataques: ~0.447  

El archivo `cybersecurity_intrusion_data.csv` debe colocarse en Google Drive o subirse manualmente a Colab antes de ejecutar el notebook. El notebook detecta automáticamente la ruta o solicita la carga.

---

## Requisitos del entorno

```bash
pip install -r requirements.txt
```

| Librería      | Versión mínima |
|---------------|----------------|
| numpy         | ≥ 1.24         |
| pandas        | ≥ 2.0          |
| matplotlib    | ≥ 3.7          |
| scikit-learn  | ≥ 1.3          |
| ipython       | ≥ 8.0          |

> Compatible con **Google Colab** (entorno recomendado) y Jupyter Notebook local.

---

## Estructura del repositorio

```
.
├── Pipeline_Evaluacion_Auditoria_Impacto_Operativo.ipynb   # Notebook principal
├── requirements.txt                                         # Dependencias
└── README.md                                                # Este archivo
```

Los resultados se generan automáticamente en la carpeta `resultados_pipeline_final/` al ejecutar el notebook:

```
resultados_pipeline_final/
├── auditoria_dataset.csv
├── tabla_comparativa_reporte.csv
├── matrices_confusion_modelos_finales.png
├── curva_roc_modelos_finales.png
├── tradeoff_recall_precision_f1.png
├── importancia_variables_random_forest.png
├── impacto_operativo.csv
├── limitaciones_y_mejoras.csv
├── seleccion_final.json
└── resumen_final_reporte.txt
```

---

## Pasos de ejecución

### Opción A — Google Colab (recomendado)

1. Abrir el notebook en Colab: `Archivo → Subir notebook`
2. Montar Google Drive cuando el notebook lo solicite
3. Colocar `cybersecurity_intrusion_data.csv` en la raíz de Drive o en `Colab Notebooks/`
4. Ejecutar todas las celdas en orden: `Runtime → Run all`

### Opción B — Jupyter local (Debian / Linux)

```bash
# Clonar el repositorio
git clone https://github.com/<usuario>/Pipeline_Evaluacion_Auditoria_Impacto_Operativo.git
cd Pipeline_Evaluacion_Auditoria_Impacto_Operativo

# Instalar dependencias
pip install -r requirements.txt

# Colocar el CSV en la misma carpeta del notebook
# Luego abrir Jupyter
jupyter notebook Pipeline_Evaluacion_Auditoria_Impacto_Operativo.ipynb
```

---

## Estructura del pipeline (21 celdas)

| Celda | Descripción |
|-------|-------------|
| 1  | Importar librerías y crear carpeta de resultados |
| 2  | Cargar dataset (Colab, Drive o carga manual) |
| 3  | Auditoría inicial del dataset |
| 4  | Preparación de variables y feature engineering |
| 5  | División 60/20/20 con estratificación |
| 6  | Regularización mediante ruido gaussiano en entrenamiento |
| 7  | Preprocesamiento y definición de modelos |
| 8  | Función de métricas |
| 9  | Entrenamiento y evaluación por umbrales en validación |
| 10 | Selección de umbral óptimo y evaluación final en prueba |
| 11 | Matrices de confusión gráficas |
| 12 | Explicación operativa de los cuadrantes |
| 13 | Curva ROC comparativa |
| 14 | Gráfica trade-off: Recall vs Precisión vs F1 |
| 15 | Importancia de variables — Random Forest |
| 16 | Análisis de impacto operativo (costo FN=10, FP=1) |
| 17 | Selección final del modelo óptimo |
| 18 | Limitaciones y mejoras futuras |
| 19 | Exportar README.md y requirements.txt |
| 20 | Resumen final automático para el reporte |
| 21 | Verificación de archivos generados |

---

## Criterio operativo de selección

- **Modelo Escudo (GNB):** se justifica cuando el costo de dejar pasar un ataque supera el costo de investigar falsas alarmas. Adecuado para infraestructura crítica, servicios financieros o etapas iniciales de monitoreo.
- **Modelo Balanceado (RF):** se justifica cuando el equipo SOC tiene capacidad limitada y necesita reducir falsas alarmas manteniendo un F1-score alto.

En producción se recomienda una arquitectura de dos capas: GNB como alerta temprana + RF como confirmación de segundo nivel.

---

## Licencia

Proyecto académico — Universidad Veracruzana 2025.
