# Customer Churn Analysis (Python + Power BI)

## 📌 Descripción
Proyecto de análisis de churn (abandono de clientes) en un dataset de telecomunicaciones.  
Incluye limpieza y análisis exploratorio en Python, y un dashboard interactivo en Power BI para visualizar patrones y drivers del churn.

---

## 🎯 Objetivo
Identificar los principales factores asociados al churn y construir un dashboard para apoyar decisiones de retención.

KPIs y análisis incluidos:
- Churn Rate (%)
- Churn por plan internacional
- Churn por llamadas a soporte (customer service calls)
- Segmentación por estado
- Segmentación por nivel de gasto (charges)

---

## 🛠️ Tecnologías utilizadas
- Python (pandas, numpy, matplotlib)
- Power BI (DAX + dashboard)
- Visual Studio Code
- Git / GitHub

---

## 📂 Dataset
Dataset público de telecomunicaciones con 3333 clientes y 21 variables.
Variable objetivo: `churn` (True = cliente se fue, False = cliente activo).

Archivos:
- `data/telco_churn.csv` (original)
- `data/telco_churn_clean.csv` (preparado para Power BI)

---

## 🔎 Principales insights
- El churn global es ~14.5%.
- Los clientes con **plan internacional** presentan un churn significativamente mayor (~42%) frente a los que no lo tienen (~11%).
- A partir de **4 llamadas a soporte**, la probabilidad de churn se dispara (indicador de incidencias no resueltas).
- Los clientes con mayor gasto muestran churn elevado, sugiriendo posibles problemas de precio/expectativas.

Estos resultados pueden utilizarse para diseñar estrategias de retención y priorizar clientes de alto riesgo.

---

## ▶️ Cómo ejecutar el proyecto

### 🔴 Paso 1 — Abrir el notebook
- Abrir `notebooks/churn_analysis.ipynb` en VS Code

### 🔴 Paso 2 — Instalar dependencias
```bash
pip install pandas numpy matplotlib
```

### 🔴 Paso 3 — Exportar dataset limpio
El notebook genera:
- `data/telco_churn_clean.csv`

### 🔴 Paso 4 — Dashboard en Power BI
- Abrir Power BI Desktop
- Importar `data/telco_churn_clean.csv`
- Abrir el dashboard guardado en `powerbi/churn_dashboard.pbix`

📁 Estructura del repositorio

data/ → datasets (original + limpio)

notebooks/ → análisis en Python

powerbi/ → dashboard Power BI (.pbix)

report/ → conclusiones (opcional)

👤 Autor

Victor Sánchez Navas
Data Analyst | SQL | Python | Power BI
LinkedIn: https://www.linkedin.com/in/victor-sanchez-navas