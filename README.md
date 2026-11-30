# Perfiles de clientes mayoristas (Caso 2)

Proyecto de la asignatura Diseño y Gestión de Proyectos de Datos (Duoc UC).

## Problema de negocio
La empresa mayorista planifica stock, despachos y promociones según el canal registrado de cada cliente (Horeca o Retail), sin conocer sus perfiles de compra reales. El objetivo del proyecto es segmentar a los clientes según su gasto por categoría (CRISP-DM).

## Fuente de datos
- **Wholesale Customers Data Set** (UCI Machine Learning Repository, Cardoso, 2014), publicado también en Kaggle: https://www.kaggle.com/datasets/binovi/wholesale-customers-data-set
- Archivo plano CSV, 440 clientes y 8 variables. Sin datos personales.

## Estructura
```
## Estructura
```
Sumativa-2-Dise-o-y-Gestion-de-Proyectos-de-Datos/
├── data/
│   ├── raw/          # datos originales (no se modifican)
│   └── processed/    # datos limpios y transformados
├── reports/figures/  # gráficos generados por el notebook
├── docs/             # diccionario de datos y bitácora de cambios
├── Limpieza y eda.ipynb
├── .gitignore
└── README.md
```

## Cómo reproducir
1. Instalar: `pip install pandas numpy matplotlib scikit-learn jupyter`
2. Abrir `Limpieza y eda.ipynb` desde la carpeta principal y ejecutar todas las celdas en orden.
3. Se regeneran `data/processed/` y `reports/figures/`.
```

## Cómo reproducir
1. Instalar: `pip install pandas numpy matplotlib scikit-learn jupyter`
2. Abrir `notebooks/01_limpieza_y_eda.ipynb` y ejecutar todas las celdas en orden.
3. Se regeneran `data/processed/` y `reports/figures/`.
