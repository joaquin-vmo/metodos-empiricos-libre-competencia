# Métodos Empíricos en Libre Competencia

Datos y códigos del libro *Métodos Empíricos en Libre Competencia*, de Andrés Gómez-Lobo y Joaquín Martínez (Facultad de Economía y Negocios, Universidad de Chile).

## Ejercicios

| Capítulo | Ejercicio | Abrir |
|---|---|---|
| 2. Estimación de demanda: productos homogéneos | [Lluvia y demanda por viajes en plataformas de *ride-sourcing*](cap02_demanda_homogeneos/lluvia_ride_sourcing) | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/joaquin-vmo/metodos-empiricos-libre-competencia/blob/main/cap02_demanda_homogeneos/lluvia_ride_sourcing/lluvia_ride_sourcing.ipynb) |

Los notebooks incluyen los resultados, así que conviene intentar el ejercicio del libro antes de abrirlos.

## Cómo usarlo

Para trabajar en el navegador, haga clic en *Abrir en Colab* y luego en *Entorno de ejecución → Ejecutar todas*. El notebook instala lo que falta y descarga los datos.

Para trabajar en su computador (lo probamos con Python 3.15):

```bash
git clone https://github.com/joaquin-vmo/metodos-empiricos-libre-competencia.git
cd metodos-empiricos-libre-competencia
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt jupyterlab
.venv/bin/jupyter lab
```

## Organización

Cada capítulo tiene su carpeta, con una subcarpeta por ejercicio:

```
capXX_tema/
└── ejercicio/
    ├── README.md            qué hace, fuentes y variables
    ├── ejercicio.ipynb      código, explicación y resultados
    └── datos/
        ├── raw/             archivos originales, sin modificar
        └── procesados/      base lista para estimar
```

Los datos originales están en una [carpeta pública de Google Drive](https://drive.google.com/drive/folders/1jpzleRZwjwoQN8xHHAcmOckYlFgiVcoF), porque GitHub no acepta archivos de más de 100 MB. Los notebooks los descargan desde ahí.

## Licencia

El código tiene licencia [MIT](LICENSE). Esa licencia no cubre los datos, que pertenecen a las fuentes indicadas en cada ejercicio y se rigen por sus condiciones.
