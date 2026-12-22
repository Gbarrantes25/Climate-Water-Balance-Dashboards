# 🌍 Climate & Water Balance Dashboards

[![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)](https://www.python.org/)
[![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat&logo=streamlit&logoColor=white)](https://streamlit.io/)
[![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=flat&logo=plotly&logoColor=white)](https://plotly.com/)
[![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Version](https://img.shields.io/badge/Version-1.0-blue.svg)]()

---

## 📋 Tabla de Contenidos

- [Descripción General](#-descripción-general)
- [Características Principales](#-características-principales)
- [Contenido del Proyecto](#-contenido-del-proyecto)
- [Herramientas y Tecnologías](#️-herramientas-y-tecnologías-utilizadas)
- [Configuración del Entorno](#️-configuración-del-entorno)
- [Estructura del Repositorio](#-estructura-del-repositorio)
- [Funcionalidades y Código Clave](#-funcionalidades-y-código-clave)
- [Vistas Previas](#️-vistas-previas-del-proyecto)
- [Autor](#-autor)
- [Licencia](#-licencia)

---

## 📃 Descripción General

Proyecto de análisis y visualización **Climatológica** desarrollado en **Python** con **Streamlit** y **Plotly**, diseñado para explorar el comportamiento histórico del clima y el balance hídrico de la India (1940-2026) a nivel país, estado y ciudad de manera interactiva. Este proyecto transforma un dataset histórico de Kaggle en un dashboard multi-página mediante:

- 🧹 **Limpieza y Transformación de Datos:** Imputación de nulos por mediana, tipado optimizado (`category`, `float32`, `boolean`) y creación de columnas derivadas (irradiancia, temperatura media, amplitud térmica, balance hídrico).
- 📈 **Agrupaciones y Métricas:** Promedios y totales por año, década, estado y ciudad, con métricas comparativas año contra año (YoY).
- 🗺️ **Visualizaciones Geográficas:** Mapas de dispersión (`Scattermap`) de radiación, temperatura, olas de calor y balance hídrico sobre el mapa de la India.
- 📊 **Visualizaciones Estadísticas:** Series de tiempo, gráficos de barras, histogramas, heatmap de correlación y rankings de ciudades (Top N).
- 🖱️ **Filtros Interactivos:** Selectores de temporada (Monzón/Sequía), estado, ciudad, año y escala temporal con actualización aislada mediante `st.fragment`.

---

## ✨ Características Principales

### 🔄 Procesamiento de Datos con Pandas
- Carga eficiente de datos en formato `.parquet` para un rendimiento óptimo.
- Tipado de datos optimizado para reducir el uso de memoria y acelerar las operaciones de agrupación.
- Cálculo de métricas climáticas derivadas como el balance hídrico (precipitación vs. evapotranspiración).

### 🚀 Optimización de Rendimiento en Streamlit
- Uso de `@st.cache_data` para evitar recalcular la carga y limpieza del dataset en cada interacción del usuario.
- Implementación de `@st.fragment` para que las secciones con filtros se actualicen de forma aislada, sin recargar todo el dashboard, mejorando la experiencia de usuario (UX).

### 🎨 Diseño Interactivo y Multi-página
- Enrutamiento multi-página nativo con `st.navigation` y `st.Page`.
- Comparativos año contra año mediante componentes `st.metric` con indicadores de tendencia (delta).
- Hallazgos y conclusiones contextualizadas por temporada en cada sección de análisis.

---

## 📊 Contenido del Proyecto

| Página | Descripción | Contenido Principal |
|--------|-------------|---------------------|
| **Inicio** | Presentación y preparación | Carga y limpieza del dataset, objetivos del proyecto y preguntas de investigación. |
| **General** | Análisis a nivel país | Comportamiento histórico de radiación solar, temperatura, brillo/duración del día, balance hídrico y correlación entre variables climáticas. |
| **Estados & Ciudades** | Análisis regional | Mismas variables climáticas filtradas y comparadas por estado y ciudad, con escala temporal seleccionable (década/año). |
| **Detalles** | Análisis geoespacial y ranking | Mapas interactivos y rankings de ciudades (Top N) por radiación, temperatura, días de ola de calor y balance hídrico, con conclusiones por temporada. |

---

## 🛠️ Herramientas y Tecnologías Utilizadas

### Software y Lenguajes
- **Python 3.12+** - Lenguaje de programación principal.
- **Streamlit** - Framework para el desarrollo del dashboard interactivo web multi-página.

### Librerías Principales
- 🐼 **Pandas** y **NumPy** - Manipulación, limpieza, tipado y agregación de datos.
- 📊 **Plotly** (`graph_objects`) - Gráficos interactivos avanzados y mapas geoespaciales (`Scattermap`).
- 📈 **Matplotlib** y **Seaborn** - Apoyo en análisis estadístico y heatmaps de correlación.

### Fuente de Datos
- 📄 **Dataset Histórico Climatológico de la India:** Obtenido de Kaggle, preprocesado y almacenado en formato `.parquet` para una carga rápida y eficiente.

### Gestor de Entorno
- 📦 **UV** - Gestor de paquetes y entornos de Python de alta velocidad.

---

## ⚙️ Configuración del Entorno

### Prerequisitos
1. Tener instalado **Python 3.12** o superior.
2. Tener instalado el gestor de paquetes `uv` (recomendado) o `pip`.

### Paso 1: Clonar el Repositorio
```bash
git clone https://github.com/Gbarrantes25/Climate-Water-Balance-Dashboards.git
cd Climate-Water-Balance-Dashboards
```
### Paso 2: Instalar Dependencias
Se recomienda usar uv por su velocidad y gestión eficiente de entornos virtuales:

```bash
uv sync
```

(Alternativa con pip: pip install streamlit pandas numpy plotly matplotlib seaborn)

### Paso 3: Ejecutar el Proyecto
Inicia el servidor local de Streamlit ejecutando el archivo principal de enrutamiento:

```bash
streamlit run app.py
```

El dashboard se abrirá automáticamente en tu navegador predeterminado en http://localhost:8501.

## 📂 Estructura del Repositorio

```
.
├── app.py                           # Configuración de página y enrutamiento (navegación principal)
├── pyproject.toml                   # Gestor y configuración de dependencias del proyecto
├── uv.lock                          # Archivo de lock del gestor de paquetes uv
├── .gitignore                       # Archivo de configuración Git
├── README.md                        # Este archivo de documentación
└── src/
    ├── assets/
    │   └── logo.svg                 # Logo e identidad visual del dashboard
    ├── data/
    │   ├── ClimaHistorico.parquet   # Dataset histórico climatológico principal
    │   └── Estados.parquet          # Dataset de referencia de estados y ciudades
    └── pages/
        ├── Inicio.py                # Carga, limpieza y presentación del proyecto
        ├── General.py               # Análisis general a nivel país
        ├── Estados_Ciudades.py      # Análisis desglosado por estado y ciudad
        └── Detalles.py              # Análisis geoespacial y ranking por ciudad
```

## 💻 Funcionalidades y Código Clave
El proyecto aprovecha las características modernas de Streamlit para optimizar el rendimiento y la mantenibilidad en aplicaciones de datos.
### 🚀 Caché de Datos (st.cache_data)
<details>
<summary>Ver implementación de caché</summary>

Evita que la carga y transformación del dataset .parquet se ejecute en cada interacción, reduciendo drásticamente el tiempo de respuesta.

```python
import streamlit as st
import pandas as pd

@st.cache_data
def cargar_y_limpiar_datos():
    # Carga eficiente desde parquet
    df = pd.read_parquet("src/data/ClimaHistorico.parquet")
    
    # Imputación y tipado optimizado
    df['temp_media'] = df['temp_max'].fillna(df['temp_max'].median())
    df = df.astype({'estado': 'category', 'temp_media': 'float32'})
    
    # Creación de columnas derivadas
    df['balance_hidrico'] = df['precipitacion'] - df['evapotranspiracion']
    
    return df

df_clima = cargar_y_limpiar_datos()
```

</details>

### ⚡ Actualización Aislada (st.fragment)
<details>
<summary>Ver implementación de fragmentos</summary>

Permite que un gráfico o sección específica se actualice al cambiar sus filtros (ej. estado o ciudad), sin recargar el resto del dashboard.

```python
@st.fragment
def mostrar_analisis_regional(df):
    estados = df['estado'].cat.categories.tolist()
    estado_sel = st.selectbox("Seleccionar Estado", estados)
    
    df_filtrado = df[df['estado'] == estado_sel]
    
    # Este gráfico solo se rerenderiza al cambiar el selectbox
    fig = px.line(df_filtrado, x='año', y='temp_media', title=f"Temperatura Media en {estado_sel}")
    st.plotly_chart(fig, use_container_width=True)
```

</details>

### 📊 Métricas Comparativas (st.metric)

<details>
<summary>Ver implementación de métricas con delta</summary>

Muestra el valor actual y su variación respecto al período anterior (YoY) de forma visual.

```python
# Cálculo de métricas
temp_actual = df_filtrado[df_filtrado['año'] == 2025]['temp_media'].mean()
temp_anterior = df_filtrado[df_filtrado['año'] == 2024]['temp_media'].mean()
delta = temp_actual - temp_anterior

st.metric(
    label="Temperatura Media (°C)",
    value=f"{temp_actual:.2f}",
    delta=f"{delta:.2f} °C",
    delta_color="inverse" # Rojo si sube (calentamiento), verde si baja
)
```
</details>

## 🖼️ Vistas Previas del Proyecto
<details>
<summary>📸 Ver Capturas de Pantalla</summary>

<img width="2310"  alt="Vista General del Dashboard" src="https://github.com/user-attachments/assets/15d2b785-4459-4f89-9315-2b59e7fe6bf8" />
<img width="2438"  alt="Análisis por Estados y Ciudades" src="https://github.com/user-attachments/assets/31f87411-d8d8-46da-aa01-c3c6f20cad46" />
<img width="2478"  alt="Análisis Geoespacial y Detalles" src="https://github.com/user-attachments/assets/542191d4-d7e4-4b8b-b8ae-0a475d846152" />

</details>

<details>
<summary>🎥 Ver Video Demostrativo</summary>

   
   Ver en YouTube: https://youtu.be/MOMsc156-kI?si=JiDq1yEtMjzFwLbC
</details>

## 👤 Autor
Giancarlo Barrantes Llanos

Business Intelligence Developer | Data Analyst


<a href="https://www.linkedin.com/in/gbarrantes25"><img width="70" height="20" alt="image" src="https://github.com/user-attachments/assets/e0d69586-c6f9-4f66-9a3d-bc8dfa146463" /></a>
<a href="https://www.instagram.com/gbarrantes25"><img width="70" height="20" alt="image" src="https://github.com/user-attachments/assets/68773029-5e0f-49da-92e9-fb93a223dd09" />
</a>
<a href="https://www.tiktok.com/@gbarrantes25"><img width="65" height="20" alt="image" src="https://github.com/user-attachments/assets/349c87c0-1f3a-4368-8517-64a6012565c0" /></a>
<a href="https://www.youtube.com/@gbarrantes25"><img width="70" height="20" alt="image" src="https://github.com/user-attachments/assets/d9e2cb69-29ec-47fc-93ae-30896a7b533d" />
</a>

## 📝 Licencia
Este proyecto está bajo la Licencia MIT - ver el archivo <a href="https://mit-license.org/">LICENSE</a> para más detalles.

## ⭐ Agradecimientos
Si este proyecto te resultó útil, considera darle una ⭐ en GitHub y compartirlo con otros profesionales de Business Intelligence.

<div align="center">
   Hecho por <a href="https://gbarrantes25.github.io/">Giancarlo Barrantes Llanos</a>
</div>
