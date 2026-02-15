# Control de Calidad en Máquinas Financieras Algorítmicas: Prevención de Fraude y Cumplimiento en la Concesión de Créditos

Trabajo de Fin de Grado – Estadística y Empresa  
Universidad Carlos III de Madrid  
Autor: **Alejandro González Romo**  
Tutor: Juan José Cervigón  
Año: 2025  



## 📌 Descripción del Proyecto

Este Trabajo de Fin de Grado desarrolla un sistema de **modelado predictivo para la detección del riesgo crediticio** utilizando técnicas de aprendizaje supervisado.
El estudio se basa en un dataset real de **LendingClub**, compuesto por más de **330.000 prestatarios** y 27 variables financieras, con el objetivo de:

- Predecir la probabilidad de impago.
- Analizar la calidad del modelo.
- Evaluar la robustez del sistema algorítmico.
- Identificar variables clave en la concesión de crédito.

## 🎯 Objetivos

- Analizar el riesgo crediticio mediante modelos de clasificación binaria.
- Implementar un modelo principal de **Regresión Logística**.
- Comparar con modelos avanzados:
  - Árboles de decisión
  - Random Forest
  - XGBoost
- Evaluar la calidad mediante métricas clásicas y avanzadas.
- Aplicar técnicas de control de calidad estadístico (PCA, MANOVA, AFE).



## 🧠 Metodología

El proyecto se divide en las siguientes fases:

### 1️⃣ Análisis Exploratorio de Datos (EDA)
- Estudio de variables numéricas, categóricas y binarias.
- Tratamiento de valores faltantes.
- Identificación de outliers (criterio de Tukey).
- Análisis del desbalance de clases.

### 2️⃣ Preprocesamiento
- Limpieza de datos.
- Codificación de variables categóricas.
- Escalado y normalización.
- Análisis de multicolinealidad.

### 3️⃣ Modelado Predictivo
Modelo principal:
- Regresión Logística Binaria

Modelos comparativos:
- Árboles de Decisión
- Random Forest
- XGBoost

### 4️⃣ Evaluación del Modelo

Métricas utilizadas:

- Matriz de Confusión
- Precisión
- Recall
- F1-Score
- AUC-ROC
- Informedness
- Markedness
- Correlación de Matthews

### 5️⃣ Control de Calidad del Modelo
- Validación cruzada estratificada (K-Fold)
- Análisis MANOVA
- Análisis de Componentes Principales (PCA)
- Análisis Factorial Exploratorio

---

## 📊 Dataset

- Fuente: LendingClub
- Periodo: 2014–2018
- Observaciones: 331.865
- Variable objetivo: `loan_status`
- Variables explicativas: 26

El dataset incluye información financiera como:
- Ingresos
- Ratio deuda-ingreso (DTI)
- Score crediticio (FICO)
- Tasa de interés
- Tipo de propiedad
- Historial crediticio

---

## 🛠️ Tecnologías Utilizadas

- Python
- R
- MATLAB
- Google Colab
- Machine Learning (scikit-learn)
- Estadística Multivariante

---

## 📈 Resultados

- La Regresión Logística mostró alta interpretabilidad y buen rendimiento.
- Modelos como Random Forest y XGBoost capturaron relaciones no lineales.
- Se confirmó la importancia de variables como:
  - DTI
  - Tasa de interés
  - FICO score
  - Ingresos anuales

El estudio demuestra la importancia del control de calidad en sistemas algorítmicos financieros, especialmente en contextos regulados.

---

## ⚖️ Marco Regulatorio

El trabajo analiza el impacto de la Directiva (UE) 2023/2225 sobre contratos de crédito al consumo y el RGPD en el uso de modelos automatizados para la evaluación crediticia.

---

## 📄 Documento Completo

El documento completo del TFG se encuentra disponible en este repositorio:

👉 `Trabajo de Fin de Grado - AGR.pdf`

---

## 👨‍💼 Sobre el Autor

Graduado en Estadística y Empresa con interés en:

- Modelos de Riesgo Crediticio
- Machine Learning aplicado a Finanzas
- Modelos Predictivos
- Control de Calidad Algorítmico
- Regulación y Model Risk
