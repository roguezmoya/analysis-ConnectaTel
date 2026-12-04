# analysis-ConnectaTel
# Análisis de una empresa de telecomunicaciones (ConnectaTel)

## Objetivo
Entender cómo usan los clientes de ConnectaTel (México y Colombia) los servicios de llamadas y mensajes, detectar comportamientos atípicos y crear segmentos de clientes por edad y nivel de uso para sugerir mejoras en la oferta de planes.

## Datasets
| Archivo | Contenido |
|---|---|
| `plans.csv` | Catálogo de planes (precio, minutos y GB incluidos, costo por extra) |
| `users_latam.csv` | Clientes: edad, ciudad, fecha de registro, plan, churn |
| `usage.csv` | Uso real: llamadas (duración) y mensajes (longitud) |

## Etapas del análisis
1. **Cargar y explorar** los tres datasets (`shape`, `info`, `head`).
2. **Calidad de datos:** nulos, sentinels (`age = -999`, `city = "?"`) y fechas posteriores a 2024.
3. **Limpieza:** mediana para `age`, `NA` para `city` y fechas imposibles; verificación MAR de los nulos de `duration` y `length` (se dejan como nulos).
4. **Summary statistics por usuario:** mensajes, llamadas y minutos por `user_id`, unidos a `users`.
5. **Visualización y outliers:** histogramas por plan, boxplots y método IQR.
6. **Segmentación:** `grupo_uso` (Bajo, Medio, Alto) y `grupo_edad` (Joven, Adulto, Adulto Mayor) con countplots.
7. **Insight ejecutivo:** problemas de datos, segmentos y recomendaciones comerciales.

## Cómo ejecutar
1. Abre `S7 Version-Estudiante-Project-ConnectaTel (Final).ipynb` en Google Colab o Jupyter.
2. Coloca `plans.csv`, `users_latam.csv` y `usage.csv` en la carpeta `/datasets/` (o ajusta las rutas en la celda 1.1).
3. Ejecuta **Run all**. Librerías: `pandas`, `numpy`, `seaborn`, `matplotlib`.

## Reproducción
El notebook sigue el orden: cargar → explorar → detectar problemas → limpiar → estadísticas → visualizar → outliers → segmentar → insights.
