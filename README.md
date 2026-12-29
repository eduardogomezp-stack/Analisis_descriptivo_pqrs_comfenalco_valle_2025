# Análisis Descriptivo de PQRS - Comfenalco Valle EPS (Primer Semestre 2025)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/eduardogomezp-stack/Analisis_descriptivo_pqrs_comfenalco_valle_2025/blob/main/notebooks/analisis_descriptivo_pqrs_comfenalco_valle.ipynb)

Proyecto de análisis descriptivo, caracterización y clasificación de las Peticiones, Quejas, Reclamos y Sugerencias (PQRS) registradas para **Comfenalco Valle EPS** durante el primer semestre de 2025, desarrollado en Python y ejecutado en Google Colab.

## 📋 Descripción del Proyecto

El estudio toma como fuente los registros abiertos de reclamos en salud de Colombia (`datos.gov.co`) correspondientes al primer semestre de 2025 (`1.039.606` registros nacionales iniciales), filtrando los casos asociados a **COMFENALCO VALLE** (`8.797` registros iniciales; `8.782` registros válidos tras depuración de duplicados).

El flujo del notebook se divide en tres grandes etapas:

1. **Caracterización y Alistamiento de Datos:**
   * Filtrado por entidad (`COMFENALCO VALLE`) y aseguramiento de tipos de datos (`str` para códigos DANE municipales y departamentales).
   * Eliminación de registros duplicados y columnas constantes (`periodo`, `ent_nombre`, `ent_tipovig_sns`, `ent_cod_sns`, `ent_alias_sn`).
   * Estandarización de campos de texto e imputación de valores nulos (`Sin dato`, `Sin tipo`, `Sin subtipo`).
   * Construcción de variables analíticas: grupos etarios según el curso de vida en Colombia, mapeo de departamentos y municipios DANE, e indicadores de migración/portabilidad.
   * Auditoría de inconsistencias (radicaciones de menores de edad a nombre propio y casos radicados fuera del municipio o departamento de afectación).
2. **Clasificación y Análisis de Pareto (80/20):**
   * Categorización analítica del tipo de PQRS (9 categorías principales de acceso, negación, autorización, prestaciones económicas, trámites y calidad de atención).
   * Agrupación de canales de recepción por modalidad (`Digital`, `Telefónico`, `Presencial / Físico`).
   * Tabulación univariada con clasificación Pareto (`Vital 80%` vs. `Trivial 20%`) y cruces multidimensionales (Tipo vs. Canal, Top 10 Causas vs. Tipo, y Ranking de problemáticas recurrentes).
3. **Análisis Estadístico y Visualización:**
   * Estadística descriptiva de la edad de los afectados (media, mediana, desviación estándar, rango intercuartílico, moda, asimetría y curtosis).
   * Análisis de tendencia temporal mensual (enero a junio de 2025) mediante regresión lineal simple.
   * Pruebas de asociación estadística Chi-cuadrado ($\chi^2$) entre variables categóricas clave (régimen, nivel de riesgo, motivo general, canal y género).
   * Generación de paneles gráficos exploratorios y estadísticos.

## 📂 Estructura Esperada del Repositorio

```text
Analisis_descriptivo_pqrs_comfenalco_valle_2025/
├── notebooks/
│   └── analisis_descriptivo_pqrs_comfenalco_valle.ipynb
├── requirements.txt
└── README.md
```

### Archivos de Entrada y Salida (Google Drive / Local)
* **Entrada:** `Reclamos_en_salud_semestre_1_2025_CSV.csv` (delimitado por `;`).
* **Salidas generadas por el notebook:**
  * `Caracterizacion_PQRS_2025_S1.xlsx`: Base limpia y tablas resumen univariadas y bivariadas.
  * `Clasificacion_Tipo_Causa_Canal_2025S1.xlsx`: Tablas de análisis de Pareto, cruces multidimensionales y ranking de problemáticas.
  * `Panel_Estadistico_PQRS_2025S1.png`: Panel visual con evolución mensual, distribución etaria, proporción de riesgo por régimen y top 8 servicios/tecnologías afectados.

## 🛠️ Requisitos e Instalación

El proyecto requiere **Python 3.10+** y las librerías especificadas en `requirements.txt`:

* `pandas`
* `numpy`
* `scipy`
* `matplotlib`
* `seaborn`
* `openpyxl`

### Ejecución en Local

1. Clona el repositorio:
   ```bash
   git clone https://github.com/eduardogomezp-stack/Analisis_descriptivo_pqrs_comfenalco_valle_2025.git
   cd Analisis_descriptivo_pqrs_comfenalco_valle_2025
   ```
2. Crea y activa un entorno virtual:
   ```bash
   python -m venv venv
   source venv/bin/activate  # En Windows: venv\Scripts\activate
   ```
3. Instala las dependencias:
   ```bash
   pip install -r requirements.txt
   ```
4. Ajusta las rutas de lectura y escritura de los archivos `.csv` y `.xlsx` en el notebook según tu directorio local y ejecuta las celdas en orden.

### Ejecución en Google Colab

1. Haz clic en el botón **Open in Colab** al inicio de este documento.
2. Monta tu Google Drive cuando el notebook lo solicite (`drive.mount('/content/drive/')`).
3. Asegúrate de contar con el archivo fuente `Reclamos_en_salud_semestre_1_2025_CSV.csv` en la ruta configurada (`/content/drive/MyDrive/Proyecto de grado/`).
4. Ejecuta todas las celdas secuencialmente.

## 📊 Principales Hallazgos Incorporados en el Análisis

* **Volumen depurado:** `8.782` PQRS válidas de Comfenalco Valle EPS en el primer semestre de 2025 (promedio mensual de `1.463,7` registros).
* **Perfil etario:** Edad media de `52,18` años y mediana de `55` años (moda en `65` años).
* **Asociaciones significativas ($p < 0,05$):** Relación estadísticamente significativa entre régimen de afiliación y motivo general, canal de atención y nivel de riesgo, y género frente a macromotivo.
