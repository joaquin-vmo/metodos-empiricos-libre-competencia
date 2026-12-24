# Lluvia y demanda por viajes en plataformas de *ride-sourcing*

Capítulo 2, sección Aplicación. [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/joaquin-vmo/metodos-empiricos-libre-competencia/blob/main/cap02_demanda_homogeneos/lluvia_ride_sourcing/lluvia_ride_sourcing.ipynb)

Usamos los viajes de Uber en Nueva York de abril de 2024 para estimar por MCO la relación entre el precio y el número de viajes por hora. Luego agregamos variables omitidas y vemos cómo cambia el coeficiente del precio. El código y los resultados están en el [notebook](lluvia_ride_sourcing.ipynb).

## Datos

| Archivo | Contenido | Fuente |
|---|---|---|
| [`fhvhv_tripdata_2024-04.parquet`](https://github.com/joaquin-vmo/metodos-empiricos-libre-competencia/releases/tag/datos-cap02) (476 MB, en Releases) | Viajes individuales, abril de 2024 | [NYC Taxi and Limousine Commission](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page), *High Volume For-Hire Vehicle Trip Records* |
| [`datos/raw/open-meteo-40.74N74.04W73m.csv`](datos/raw/open-meteo-40.74N74.04W73m.csv) | Precipitación y temperatura por hora, en UTC | [Open-Meteo](https://open-meteo.com/en/docs/historical-weather-api) |
| [`datos/procesados/viajes_hora.csv`](datos/procesados/viajes_hora.csv) | Base por hora (720 filas), lista para estimar | Elaboración propia |

No modificamos los archivos originales. La TLC advierte que los registros provienen de las propias empresas y que no garantiza su exactitud. Los datos de clima son de [Open-Meteo.com](https://open-meteo.com/), con licencia [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

## Variables de `viajes_hora.csv`

| Variable | Descripción |
|---|---|
| `hora` | Hora de inicio del viaje, en Nueva York |
| `viajes` | Viajes de Uber realizados ($Q_t$) |
| `tarifa_milla` | Suma de tarifas / suma de millas, en dólares, sin peajes, impuestos ni propinas ($p_t$) |
| `lluvia_mm` | Precipitación, en milímetros |
| `llueve` | 1 si la precipitación es mayor que cero ($L_t$) |
| `dia_semana` | 0 = lunes a 6 = domingo |
| `hora_dia` | 0 a 23 |

El único filtro es eliminar los viajes con tarifa o distancia igual o menor que cero.
