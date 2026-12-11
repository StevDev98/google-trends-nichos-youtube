# Investigación de nichos para YouTube con Google Trends

Estudio de demanda y evolución de **10 nichos** para un canal de YouTube en español de videos largos (10–40 min: documentales, minidocumentales, análisis y videoensayos). Sin Shorts.

- **Fuente:** Google Trends, búsqueda de **YouTube** (`property: "youtube"`), todo el mundo, todas las categorías.
- **Periodos:** últimos 12 meses (`today 12-m`) y últimos 5 años (`today 5-y`).
- **Alcance:** 10 nichos, 100 términos analizados (50 principales + 50 variantes), 30 grupos de comparación.
- **Fecha de la investigación:** 2026-12-11 (UTC).

## Descarga

- **Todo en un ZIP:** [google-trends-nichos-youtube.zip](https://github.com/StevDev98/google-trends-nichos-youtube/archive/refs/heads/main.zip) (o el botón verde **Code → Download ZIP** en este repositorio).
- **Página con todos los archivos enlazados:** https://cdn.jsdelivr.net/gh/StevDev98/google-trends-nichos-youtube@main/index.html
- **Archivos sueltos:** clic en cualquier archivo del repositorio y luego en *Download raw file*.

## Archivos

| Archivo | Contenido |
|---|---|
| [`01_resumen_nichos.md`](01_resumen_nichos.md) | Informe: configuración, resumen ejecutivo, resultados por nicho, descubrimientos, subnichos emergentes, limitaciones y términos a validar con vidIQ |
| [`02_resumen_terminos.csv`](02_resumen_terminos.csv) | Una fila por término y periodo (150 filas): medias, variaciones a 90 días, picos, % de ceros, tendencia y calidad del dato |
| [`03_series_temporales.csv`](03_series_temporales.csv) | Serie trimestral por término y comparación (289 filas) |
| [`04_interes_geografico.csv`](04_interes_geografico.csv) | Top 10 de países por término, N01–N07 (271 filas) |
| [`05_consultas_relacionadas.csv`](05_consultas_relacionadas.csv) | Consultas principales y en aumento por término (215 filas) |
| [`06_oportunidades_contenido.csv`](06_oportunidades_contenido.csv) | 60 ideas de video (6 por nicho) con evidencia, formato, duración y confianza |
| [`07_metadatos.json`](07_metadatos.json) | Configuración, 30 comparaciones con URL, variantes probadas, errores y trazabilidad |
| [`08_datos_originales/`](08_datos_originales/) | Procedimiento de reexportación de los CSV originales y peticiones exactas por comparación |

## Lectura rápida

1. En YouTube la demanda medible está en el nombre propio corto y en inglés, no en la frase larga en español; la única frase larga con datos es "Historia de McDonald's".
2. Mayor demanda estable: `Windows XP` (N09), `Nokia` (N01), `Inteligencia artificial` y `AGI` (N03), `Dark web` y `Lost media` (N02), `Imperio romano` (N04).
3. Mayor crecimiento sostenido: `Geopolítica` (N06), de 16 en 2021 a 71 en 2025.
4. Crecimientos de actualidad: `Arqueología`, `Consolas retro`, `Theranos`, `Ciudades abandonadas` y `Teléfonos antiguos`.
5. Nichos con datos insuficientes en sus términos literales: N08 Psicología y N10 Estafas (salvo empresas y personajes).

## Aviso sobre los datos

Google Trends devuelve índices relativos 0–100 normalizados **dentro de cada grupo de comparación**; no son volúmenes de búsqueda y no se pueden comparar entre grupos distintos. Miden búsquedas dentro de YouTube, no visualizaciones, retención ni competencia: sirven para priorizar, no para decidir sin vidIQ.
