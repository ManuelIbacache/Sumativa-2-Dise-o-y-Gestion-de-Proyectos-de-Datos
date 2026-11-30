# Bitácora de cambios

| Fecha | Commit | Etapa CRISP-DM | Cambio realizado | Motivo |
|---|---|---|---|---|
| 30-11-2026 | 9250b92 | Data Understanding | Estructura de carpetas, README y datos originales en `data/raw/` | Separar datos originales de los procesados y documentar el proyecto |
| 30-11-2026 | 9595d94 | Data Preparation | Diagnóstico de calidad; renombrado de columnas; decodificación de canal y región; creación de `gasto_total` y `atipico`; log(1+x) y estandarización | Asegurar consistencia y preparar los datos para el modelo |
| 30-11-2026 | 25e062f | EDA | Hallazgos, 4 gráficos y decision gate | Responder a los objetivos de la Semana 3 |
| 30-11-2026 | 3ba4c63 | EDA | Mejor contraste del mapa de calor y leyenda del histograma | Legibilidad de las visualizaciones |
| 30-11-2026 | (este commit) | Documentación | Diccionario de datos y bitácora | Trazabilidad del proyecto |

## Decisiones técnicas
- **No se eliminan atípicos:** son clientes reales de gran volumen; se marcan y se reduce su peso con log(1+x).
- **No se imputan datos:** no hay valores nulos.
- **Se usa mediana y Spearman en el EDA:** son medidas robustas frente a la asimetría y los clientes extremos.
