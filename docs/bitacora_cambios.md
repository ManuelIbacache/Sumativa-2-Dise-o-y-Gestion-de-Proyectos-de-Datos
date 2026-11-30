# Bitácora de cambios

| Fecha | Commit | Etapa CRISP-DM | Cambio realizado | Motivo |
|---|---|---|---|---|
| 30-11-2026 | f38377d | Data Understanding | Estructura de carpetas, README, .gitignore y datos originales en `data/raw/` | Separar datos originales de los procesados y documentar el proyecto |
| 30-11-2026 | 1eb2e4b | Data Preparation y EDA | Notebook con diagnóstico, limpieza, transformación, EDA, 4 gráficos y decision gate; datos procesados | Preparar los datos y responder a los objetivos de la Semana 3 |
| 30-11-2026 | 527df9b | Documentación | Diccionario de datos y bitácora | Trazabilidad del proyecto |
| 30-11-2026 | (este commit) | Documentación | Actualización del README y de la bitácora | Coherencia entre la documentación y el repositorio |

## Decisiones técnicas
- **No se eliminan atípicos:** son clientes reales de gran volumen; se marcan y se reduce su peso con log(1+x).
- **No se imputan datos:** no hay valores nulos.
- **Se usa mediana y Spearman en el EDA:** son medidas robustas frente a la asimetría y los clientes extremos.
