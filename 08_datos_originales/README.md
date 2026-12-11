# 08_datos_originales

Esta carpeta debería contener los CSV descargados directamente de Google Trends, sin transformar.
En esta ejecución no se pudieron guardar como archivo: los CSV se obtienen de endpoints del propio
dominio `trends.google.com` que exigen la cookie de sesión del navegador y la app no permite escribir
en la carpeta del proyecto desde el navegador. En su lugar se conserva aquí:

- `consultas_api_por_comparacion.txt`: la petición exacta (payload de `/trends/api/explore`) de cada uno
  de los 30 grupos de comparación, para reproducir la descarga en un clic.
- Este README con el procedimiento y la equivalencia entre lo original y lo derivado.

## Cómo reexportar los CSV originales

1. Abrir la URL de la comparación que está en `07_metadatos.json` (campo `url`) con la búsqueda en modo
   **YouTube** activa (Google Trends recuerda el último tipo de búsqueda usado).
2. En el gráfico de interés, menú ⋮ → **Descargar CSV**. Ese archivo es la serie semanal original
   (53 puntos en 12 meses, 261 en 5 años) con todas las columnas por término.
3. En cada bloque "Interés por zona" y "Consultas relacionadas", menú ⋮ → **Descargar CSV**.
4. Guardar los archivos en esta carpeta manteniendo el nombre del grupo (`N01-C1`, `N02-V1`, …).

Alternativa por API (misma sesión del navegador), con el payload del archivo de texto:

- `GET /trends/api/explore?hl=es&tz=0&req=<payload URL-encoded>` → devuelve los widgets y sus tokens.
- `GET /trends/api/widgetdata/multiline?hl=es&tz=0&req=<request del widget>&token=<token>` → serie completa.
- `GET /trends/api/widgetdata/multiline/csv?...` → el mismo CSV que ofrece la interfaz.
- `GET /trends/api/widgetdata/comparedgeo?...` → interés por región.
- `GET /trends/api/widgetdata/relatedsearches?...` → consultas principales y en aumento.

## Qué hay y qué no en los archivos derivados

| Archivo | Contenido | Relación con el original |
|---|---|---|
| `02_resumen_terminos.csv` | Medias, variaciones, picos y % de ceros por término y periodo | Derivado de la serie semanal original; los índices se conservan tal cual (0-100) |
| `03_series_temporales.csv` | Serie trimestral por término | Media aritmética de los puntos semanales de cada trimestre; `indice_original` conserva el valor publicado redondeado |
| `04_interes_geografico.csv` | Top 10 de países por término | Copia literal de `geoMapData` (índice 0-100 por término) |
| `05_consultas_relacionadas.csv` | Consultas principales y en aumento | Copia literal de `rankedList`, con el texto y el valor formateado tal como los devuelve Trends |

No se ha inventado ningún dato: todo valor de los CSV proviene de la API o de una media declarada de sus
puntos semanales.
