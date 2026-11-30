# Diccionario de datos

Fuente: Wholesale Customers Data Set (UCI / Kaggle). 440 registros, uno por cliente.
Montos en unidades monetarias (u.m.), gasto anual.

| Variable original | Variable limpia | Tipo | Descripción | Valores / rango | Uso |
|---|---|---|---|---|---|
| Channel | canal | Categórica (nominal) | Canal de venta del cliente | Horeca (1), Retail (2) | Describir perfiles |
| Region | region | Categórica (nominal) | Región del cliente | Lisboa (1), Oporto (2), Otra (3) | Describir perfiles |
| Fresh | frescos | Numérica (entera) | Gasto anual en productos frescos | 3 – 112.151 | Segmentar |
| Milk | lacteos | Numérica (entera) | Gasto anual en lácteos | 55 – 73.498 | Segmentar |
| Grocery | abarrotes | Numérica (entera) | Gasto anual en abarrotes | 3 – 92.780 | Segmentar |
| Frozen | congelados | Numérica (entera) | Gasto anual en congelados | 25 – 60.869 | Segmentar |
| Detergents_Paper | detergentes_papel | Numérica (entera) | Gasto anual en detergentes y papel | 3 – 40.827 | Segmentar |
| Delicassen | delicatessen | Numérica (entera) | Gasto anual en delicatessen | 3 – 47.943 | Segmentar |
| — | gasto_total | Numérica (entera) | Suma de las 6 categorías (variable creada) | 904 – 199.891 | Describir / priorizar |
| — | atipico | Booleana | True si el cliente tiene algún gasto atípico (regla IQR) | True / False | Control de calidad |

Archivos procesados:
- `data/processed/clientes_limpio.csv`: variables limpias en u.m. (para análisis y Power BI).
- `data/processed/clientes_modelo.csv`: 6 variables de gasto con log(1+x) y estandarizadas (media 0, desv. 1), para el modelamiento.
