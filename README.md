# Tutoriales de Machine Learning con Python

Notebooks de práctica para aprender los fundamentos de ciencia de datos y machine learning con Python. Cada carpeta es un tema independiente que incluye su notebook y sus datos.

## Contenido

| Módulo | Descripción |
|--------|-------------|
| [panda-basico](panda-basico/) | Introducción a **pandas**: selección de columnas y filas, filtrado por tipo de dato y filtrado por condiciones. |

### panda-basico

Notebook: [pandas.ipynb](panda-basico/pandas.ipynb)

Se trabaja con [peliculas.csv](panda-basico/data/peliculas.csv), un conjunto de datos de unas 4,900 películas de IMDb (director, duración, recaudación, presupuesto, puntuación IMDb, likes de Facebook, etc.).

Temas cubiertos:

- **Carga de datos** con `pd.read_csv`.
- **Selección de columnas**: una columna (`df['col']`), varias columnas (`df[['a', 'b']]`) y con `df.loc[:, [...]]`.
- **Selección por tipo de dato**: `df.dtypes`, `select_dtypes(include=...)`, `select_dtypes(exclude=...)` y `df.filter(like=...)`.
- **Selección por posición con `iloc`**: una fila, rangos de filas, filas no consecutivas y combinaciones de filas y columnas (`df.iloc[3:6, 2:6]`).
- **Filtrado por condiciones con `loc`**: condiciones simples y combinadas con `&` (y) y `|` (o).

## Requisitos

- Python 3.12
- pandas
- Jupyter (o VS Code con la extensión de Jupyter)

## Instalación

```bash
git clone <url-del-repositorio>
cd tutorial-ml

python3 -m venv .venv
source .venv/bin/activate        # En Windows: .venv\Scripts\activate

pip install pandas jupyter
```

## Uso

Ejecuta los notebooks **desde la carpeta de cada módulo**, ya que las rutas a los datos son relativas (por ejemplo, `data/peliculas.csv`):

```bash
cd panda-basico
jupyter notebook pandas.ipynb
```

## Estructura del proyecto

```
tutorial-ml/
├── panda-basico/
│   ├── pandas.ipynb
│   └── data/
│       └── peliculas.csv
├── .gitignore
├── LICENSE
└── README.md
```

## Licencia

Este proyecto se distribuye bajo la licencia MIT. Consulta el archivo [LICENSE](LICENSE) para más detalles.
