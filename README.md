# ETL Countries — Pipeline de datos (Bronze / Silver / Gold)

## Resumen

Proyecto ETL construido en Python para extraer, transformar y agregar datos de países a partir de la API pública `restcountries.com`. Implementé un pipeline modular siguiendo la arquitectura medallion (Bronze → Silver → Gold) que captura datos raw, realiza limpieza y transforma los datos para producir artefactos listos para análisis y visualización.

Este repositorio demuestra habilidades clave de Data Engineering: diseño de pipelines ETL, consumo de APIs, modelado de datos tabular con pandas, limpieza y agregaciones, salida en CSV y buenas prácticas reproducibles.

## ¿Por qué es interesante para reclutadores?

- Pipeline modular y legible que sigue la arquitectura medallion (Bronze/Silver/Gold).
- Código orientado a producción: manejo de errores, logs sencillos y guardado estructurado de artefactos.
- Entregables claros (CSV) listos para análisis o consumo por BI/analíticas.
- Demuestra habilidades técnicas en Python, requests, pandas, manipulación de JSON, y diseño de transformaciones y agregaciones.

## Estructura del proyecto

- `notebook/ETL_Countries.ipynb`: Notebook principal con el pipeline completo (implementado en clases: `BronzeLayer`, `SilverLayer`, `GoldLayer`) y la función `run_etl_pipeline()` para ejecutar todo.
- `data/bronze/`: datos raw (JSON) extraídos de la API.
- `data/silver/`: datasets transformados (CSV) por país.
- `data/gold/`: datasets agregados y optimizados para análisis (CSV): resumen por continente, resumen por moneda, densidad poblacional.

Ejemplo de archivos generados:

- `data/bronze/countries_bronze.json`
- `data/silver/countries_silver_country_base.csv`
- `data/gold/countries_gold_continent_summary.csv`
- `data/gold/countries_gold_currency_summary.csv`
- `data/gold/countries_gold_population_density.csv`

## Tecnología y dependencias

- Python 3.8+ (probado con 3.8 - 3.11)
- requests
- pandas

Recomendación: usar un entorno virtual (venv/conda) y un `requirements.txt` con las versiones exactas cuando se vaya a desplegar o integrar en CI.

## Arquitectura y contrato (resumen técnico)

Contract (entradas/salidas):

- Input: Ninguno obligatorio; el pipeline consulta la API pública `https://restcountries.com/v3.1/all?fields=...`.
- Outputs: Archivos en `data/bronze/`, `data/silver/` y `data/gold/` en formatos JSON y CSV.
- Errores: Si la extracción falla, el pipeline captura la excepción y devuelve un diccionario vacío desde el nivel Bronze.

Formatos de salida principales:

- Bronze: JSON con `extraction_timestamp`, `source`, `country_count` y `raw_data`.
- Silver: CSV con la base de países (nombre, nombre oficial, región, subregión, población, área, capital, idiomas, monedas, timezones, flags).
- Gold: CSVs agregados (densidad poblacional, resumen por continente, resumen por monedas).

Edge cases manejados (implementados):

- Capitales ausentes → `N/A`.
- Campos numéricos ausentes → se sustituyen por 0 o NA según corresponda.
- División por área cero → se evita usando `pd.NA` en lugar de 0 para producir NaNs en densidad.

## Cómo ejecutar (rápido, en Google Colab)

Este proyecto está pensado para ejecutarse fácilmente en Google Colab. A continuación tienes varias formas de correrlo y cómo persistir los outputs (recomendado: Google Drive).

Opción A — Abrir el notebook directamente en Colab

1. Abre Google Colab: https://colab.research.google.com
2. Selecciona "File → Open notebook" → pestaña "GitHub" y pega la URL de este repositorio, o utiliza "Upload" para subir localmente `notebook/ETL_Countries.ipynb`.
3. En la primera celda del notebook instala dependencias (si es necesario):

```python
!pip install --quiet requests pandas
```

4. Ejecuta las celdas del notebook en orden. El pipeline imprimirá el progreso (Bronze → Silver → Gold) y guardará archivos en la ruta `data/` del entorno de Colab (`/content/data/...`).

Opción B — Clonar el repositorio en Colab y ejecutar como script

1. En una celda de Colab, clona el repo (sustituye `<GITHUB_REPO_URL>` por la URL pública de tu repo):

```python
!git clone <GITHUB_REPO_URL>
%cd ETL_countries_api
!pip install --quiet requests pandas
python -c "from notebook.ETL_Countries import run_etl_pipeline; run_etl_pipeline()"
```

Persistencia de resultados (recomendado)

Por defecto los archivos se generan en el filesystem temporal de Colab y se pierden cuando termina la sesión. Para guardar persistentemente los outputs usa Google Drive:

1. Monta Google Drive en Colab:

```python
from google.colab import drive
drive.mount('/content/drive')
```

2. Crea una ruta en tu Drive para guardar los datos y (opcional) actualiza las rutas en el notebook para escribir en `/content/drive/MyDrive/<tu-carpeta>/ETL_countries/data/`.

3. Si prefieres no editar el notebook, después de ejecutar descarga los CSV/JSON generados desde el panel izquierdo de Colab o usa comandos `!cp` para copiar los archivos a tu Drive montado.

Notas y recomendaciones

- Para reproducibilidad en CI/local, añade un `requirements.txt` con versiones fijadas.
- Si automatizas en Colab (por ejemplo para una demo), clona el repo y ejecuta el script desde una celda para tener control total de instalación y outputs.
- El notebook incluye logs sencillos para seguir el progreso y funciones para guardar los artefactos en `data/`.

## Insights y resultados rápidos

- Se obtiene una tabla de densidad poblacional ordenada (países con mayor densidad).
- Resumen por continente con población total, área total y densidad promedio.
- Conteo de países por moneda, útil para análisis económicos o regionales.

Ejemplo (qué puede buscar un analista):

- ¿Qué continentes concentran mayor población relativa por km²?
- ¿Qué monedas se usan en más países (posibles oportunidades de análisis económico)?

## Buenas prácticas demostradas

- Separación de responsabilidades mediante la arquitectura medallion (clases por nivel).
- Salida reproducible y directory-based (guardado en `data/bronze|silver|gold`).
- Uso de pandas para transformaciones, `.explode()` para arrays (monedas), y groupby/agg para agregaciones.

## Próximos pasos recomendados (para ampliar el proyecto)

1.  Añadir un `requirements.txt` y/o `pyproject.toml`.
2.  Añadir pruebas unitarias mínimas (pytest) para validar transformaciones (ej.: validación del dataframe silver/base y agregaciones gold).
3.  Integrar en CI (GitHub Actions): ejecutar tests y validar que el pipeline corre sin fallos en un entorno limpio.
4.  Añadir logging estructurado (logging library) y gestión de retries para llamadas a la API.
5.  Añadir una carpeta `notebooks/` con análisis reproducible y visualizaciones (Plotly/Matplotlib).

## ¿Qué demuestro con este proyecto?

- Experiencia real consumiendo APIs y transformando JSON a formatos tabulares listos para análisis.
- Capacidad para diseñar pipelines ETL simples pero robustos y documentarlos.
- Familiaridad con pandas para limpiezas, transformaciones y agregaciones a escala moderada.
- Orientación a reproducibilidad: outputs versionados en carpetas por nivel (bronze/silver/gold).
