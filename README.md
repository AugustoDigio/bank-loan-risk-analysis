# 📊 Análisis de Riesgo Crediticio — Bank Loan Portfolio

Análisis end-to-end de una cartera de ~90.000 préstamos bancarios, con el objetivo
de identificar qué variables se relacionan con el riesgo de default (impago) y
comunicar los hallazgos mediante un dashboard interactivo.

Proyecto de portfolio realizado como parte de mi formación en la Tecnicatura en
Análisis y Gestión de Datos en Organizaciones (UBA), orientado a roles de
Data Analyst en el sector fintech/banca.

---

## 🎯 Pregunta de negocio

> ¿Qué características de un préstamo y de un solicitante están más asociadas
> al riesgo de default, y cómo varía ese riesgo según el propósito del préstamo?

Preguntas específicas respondidas:
1. ¿Qué proporción de la cartera termina en default?
2. ¿El Credit Score por sí solo predice bien el riesgo?
3. ¿Existe una relación entre el monto solicitado, el ingreso del solicitante y el riesgo?
4. ¿Qué propósitos de préstamo son más riesgosos que otros?

---

## 🛠️ Stack utilizado

| Etapa | Herramienta |
|---|---|
| Limpieza y transformación de datos | Python (Pandas, NumPy) |
| Análisis exploratorio | Jupyter Notebooks |
| Consultas y agregaciones | SQL (SQLite) |
| Visualización estática | Matplotlib, Seaborn |
| Dashboard interactivo | Power BI |

---

## 📁 Estructura del repositorio

```
bank-loan-analysis/
├── data/
│   ├── raw/                    # Dataset original, sin modificar
│   └── processed/              # Dataset limpio + base SQLite
├── notebooks/
│   ├── 01_eda.ipynb            # Carga, limpieza y exploración inicial
│   ├── 02_sql_analysis.ipynb   # Consultas SQL para responder preguntas de negocio
│   └── 03_visualizaciones.ipynb # Gráficos con Matplotlib/Seaborn
├── dashboard/
│   └── bank_loan_risk_dashboard.pbix
└── README.md
```

---

## 🧹 Proceso de limpieza de datos

El dataset original (100.514 filas) tenía varios problemas típicos de datos
bancarios reales, que fueron identificados y corregidos:

- **10.728 filas duplicadas** — eliminadas.
- **~514 filas completamente vacías** (basura al final del archivo) — eliminadas.
- **Nulos en variables clave** (Annual Income y Credit Score, ~19.6% cada una) —
  imputados con la mediana, para no perder información al eliminarlos.
- **Placeholder disfrazado de dato real**: 12.79% de los valores de "Current Loan
  Amount" tenían el código `99999999`, usado como marcador de valor faltante en
  vez de dejarse como nulo. Se detectó por su efecto distorsivo en la media vs.
  la mediana, y se corrigió tratándolo como nulo e imputando con la mediana.
- **Error de carga en Credit Score**: un subconjunto de valores estaba
  multiplicado por 10 (ej. 7510 en vez de 751), detectado al notar un máximo
  imposible (score real: 300-850). Se corrigió dividiendo por 10 los casos
  fuera de rango.
- Columna con 53% de nulos ("Months since last delinquent") descartada por
  baja confiabilidad.

**Dataset final: 89.785 filas limpias, 0 valores nulos.**

---

## 🔍 Hallazgos principales

**1. Tasa de default general: 25.2%** — 1 de cada 4 préstamos de la cartera
termina en default (Charged Off).

**2. El Credit Score aislado predice poco.** La diferencia de score promedio
entre quienes pagan (723) y quienes caen en default (715) es de apenas 8
puntos — insuficiente para ser un buen predictor por sí solo. La distribución
de ambos grupos se superpone casi por completo.

**3. La relación monto/ingreso sí es una señal más consistente.** Los
préstamos que terminan en default representan en promedio el **28.1%** del
ingreso anual del solicitante, contra **24.6%** en los que se pagan.

**4. El propósito del préstamo es el mejor segmentador de riesgo encontrado.**
Existe una jerarquía clara:
   - Alto riesgo (>30%): préstamos para negocio (small business 46.7%,
     business loan 35%)
   - Riesgo medio (22-28%): consolidación de deuda, gastos médicos
   - Bajo riesgo (<20%): compra de auto (17.4%, el más seguro de la cartera)

**Limitación documentada:** la distribución de Credit Score muestra un pico
artificial en el valor de la mediana (~730), producto de la imputación del
19.6% de valores faltantes con ese método. Esto se señala como una limitación
conocida del análisis, no como un patrón real de los datos.

---

## 📈 Dashboard

El dashboard interactivo en Power BI permite explorar la cartera en tiempo
real, con filtros por tipo de propiedad (Home Ownership) y plazo del préstamo
(Term), además de:

- KPIs generales (volumen, ingreso promedio, tasa de default)
- Tasa de default por propósito del préstamo
- Relación Credit Score vs. ratio préstamo/ingreso, coloreada por resultado

*(Captura del dashboard / GIF de la interacción — agregar acá)*

---

## 🚀 Cómo reproducir el análisis

1. Cloná el repositorio
2. Instalá las dependencias:
   ```
   pip install pandas numpy matplotlib seaborn jupyter
   ```
3. Ejecutá los notebooks en orden: `01_eda.ipynb` → `02_sql_analysis.ipynb` → `03_visualizaciones.ipynb`
4. Abrí `dashboard/bank_loan_risk_dashboard.pbix` con Power BI Desktop (gratuito)

---

## 👤 Autor

**Augusto Di Giovambattista**
[LinkedIn](https://linkedin.com/in/augusto-di-giovambattista) · [GitHub](https://github.com/AugustoDigio)
