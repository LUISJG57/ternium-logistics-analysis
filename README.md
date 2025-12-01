# Ternium Logistics Cost Analysis

**Concentración en Inteligencia Artificial — Tecnológico de Monterrey (Gpo 101)**
**Entrega Final — Noviembre 2025**

> Análisis de costos de flete de Ternium para identificar los determinantes estructurales del costo logístico por tonelada y estimar el potencial de ahorro bajo políticas alternativas de asignación de rutas y transportistas.

---

## Equipo

| Nombre | Matrícula |
|---|---|
| Fernanda Vásquez | A00837164 |
| Luis Gerardo Juárez García | A00836928 |
| Julio César Madrigal John | A01737106 |
| Joseph Elí Pulido | A01831526 |
| Sergio David Laverde | A01831525 |

**Profesor:** Raúl Valente Ramírez Velarde

---

## Descripción del Proyecto

Este proyecto analiza la red de transporte terrestre de **Ternium** (empresa siderúrgica con operaciones en México) para responder la pregunta: *¿cómo interactúan distancia, tiempo, peso, corredor y transportista en la formación del costo por tonelada, y cuánto podría reducirse bajo escenarios contrafactuales realistas?*

El costo promedio observado es de **761 MXN/Tn**, con una dispersión muy alta (87–13,492 MXN/Tn), lo que revela ineficiencias estructurales accionables. Los escenarios contrafactuales muestran ahorros potenciales de **3–9%** sobre el costo promedio.

---

## Framework Metodológico

El análisis combina tres enfoques complementarios en una triangulación metodológica:

### 1. Machine Learning Explicable (ML)
- **Random Forest**, **Gradient Boosting** y **MLP** para capturar no-linealidades e interacciones complejas entre distancia, tiempo, peso, ruta y transportista.
- Importancia de variables por permutación y análisis SHAP para identificar drivers dominantes.

### 2. Econometría Estructural (OLS con Efectos Fijos)
Modelo en logaritmos con efectos fijos por ruta y transportista:

```
log(CostoxTnirt) = β1·log(Distancia) + β2·log(Tiempo) + β3·log(Peso) + αr + γprov + δt + εirt
```

Alcanza un **R² = 0.94** sobre log(CostoxTn), proporcionando elasticidades interpretables y lecturas causales disciplinadas.

### 3. Series de Tiempo (ARIMA)
- Modelos ARIMA(1,1,1) por ruta y transportista para detectar tendencias, volatilidad y posibles cambios de régimen en el costo semanal por tonelada.

---

## Estructura del Repositorio

```
.
├── analisis/
│   ├── Data analyst/
│   │   ├── Estatal-Delitos-2015-2025_sep2025.csv   # Índice de peligrosidad por estado
│   │   ├── analisisPreliminar.ipynb                 # Análisis exploratorio inicial
│   │   └── data.xlsx                                # Datos procesados
│   ├── data/
│   │   └── Viajes Sep-Dic 24 v2.xlsx               # Dataset principal de viajes
│   ├── modelsML/
│   │   ├── modelos.py                               # Clases de modelos ML (RF, GB, MLP, OLS)
│   │   └── Visualizer.py                            # Visualizaciones de resultados ML
│   ├── modelos.ipynb                                # Notebook principal de análisis y modelos
│   └── modelos.html                                 # Exportación HTML del notebook
├── dashboard/
│   ├── dashboard.py                                 # App principal Streamlit
│   ├── data_processor.py                            # Carga y transformación de datos
│   ├── ml_models.py                                 # Integración de modelos ML en el dashboard
│   ├── map_utils.py                                 # Visualizaciones de rutas en mapa (Plotly)
│   ├── config.py                                    # Configuración del dashboard
│   └── requirements.txt                             # Dependencias del proyecto
├── Entrega Final Equipo 02.pdf                      # Paper académico completo
└── Presentación Final.pdf                           # Presentación ejecutiva
```

---

## Hallazgos Principales

### Dispersión de Costos
El sistema de fletes opera con una base fuertemente determinada por variables operativas pero con una dispersión muy elevada. El costo por tonelada tiene una **media de 761 MXN/Tn** y una **desviación estándar de 711 MXN/Tn**.

### Rutas de Alto Costo
Rutas cortas como **NL–Saltillo** y corredores hacia **Laredo** aparecen entre 3 y 3.6 desviaciones estándar por encima de la media en costo normalizado por km/min, revelando que los costos fijos y sobrecocostos regulatorios en tramos aduaneros distorsionan la estructura tarifaria.

### Drivers del Costo (Framework de 3 Capas)
| Capa | Variables |
|---|---|
| **Drivers Estructurales** | Distancia (km), Peso total (ton), Ruta (Ori-Dest) |
| **Fricciones Operativas** | Tiempo de viaje (min), Índice PeligroRuta, Volatilidad temporal |
| **Arquitectura Contractual** | Transportista, Estructura de tarifas, Volumen asignado |

### Escenarios Contrafactuales
| Estrategia | Reducción de Costo |
|---|---|
| Homogeneizar eficiencia al nivel del mejor transportista | 761 → 710 MXN/Tn **(6–7%)** |
| Eliminar rutas extremas | 761 → 736 MXN/Tn **(3–4%)** |
| Priorizar transportistas eficientes + rutas menos riesgosas | 761 → 699 MXN/Tn **(8–9%)** |

---

## Dashboard Interactivo

El dashboard está construido con **Streamlit** y permite:
- Explorar rutas origen–destino con mapa interactivo de México
- Ver métricas clave: costo promedio, distancia, tiempo, viajes realizados
- Comparar empresas transportistas en la misma ruta
- Analizar importancia de features del modelo ML
- Descomponer el precio en sus componentes (distancia, tiempo, peso, empresa)

### Instalación y Ejecución

```bash
cd dashboard
pip install -r requirements.txt
streamlit run dashboard.py
```

**Dependencias principales:** `streamlit`, `pandas`, `numpy`, `scikit-learn`, `tensorflow`, `plotly`, `shap`

---

## Datos

- **Dataset principal:** Viajes de transporte Ternium Sep–Dic 2024 (nivel viaje individual)
- **Dataset auxiliar:** Índice Estatal de Delitos 2015–2025 (SESNSP) para construir la variable PeligroRuta
- **Variables clave:** CostoxTn, Distancia, Tiempo, Peso Total, Ori-Dest, Nombre (transportista), Tipo transporte

---

## Referencias

- Camisón-Haba, S., & Clemente-Almendros, J. A. (2019). Transport cost models.
- Chung and Kang (2015); Shen et al. (2009). ML for logistics demand forecasting.
- Xu X., Yang H-C., Jeong K., Bui W., Ravulaparthy S., Laarabi H., Needell ZA and Spurlock CA (2024). CatBoost/Random Forest with SHAP for logistics.
- Karri Rantasila & Lauri Ojala (2012). Measurement of logistics costs at industry level.
- Ternium (n.d.). Red de transporte terrestre México.
