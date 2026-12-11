# Investigación de nichos para YouTube con Google Trends
**Fecha de investigación:** 2026-12-11 (UTC)
**Autor del proceso:** agente de investigación (FreeMilk)
**Objetivo:** demanda y evolución de búsqueda de 10 nichos candidatos para un canal de YouTube en español de videos largos (10-40 min: documentales, minidocumentales, análisis y videoensayos). Sin Shorts.

## 1. Configuración utilizada

| Parámetro | Valor |
|---|---|
| Fuente | Google Trends (trends.google.com), API interna de Explore |
| Tipo de búsqueda | **YouTube** (`gprop=youtube`, `property: "youtube"`) en todas las consultas |
| Ubicación | Todo el mundo (región `WW`) |
| Categoría | Todas las categorías |
| Periodo principal | Últimos 12 meses: 2025-12-11 → 2026-12-11 (`today 12-m`) |
| Periodo secundario | Últimos 5 años: 2021-12-11 → 2026-12-11 (`today 5-y`) |
| Comparaciones | 5 términos por nicho (grupo `C1` = 12 meses, `C2` = 5 años) |
| Variantes | Un grupo de 5 variantes por nicho (`V1`, solo 12 meses) para los términos sin datos suficientes |
| Interfaz | `hl=es`, `tz=0` (formato de fechas en español, sin desfase horario) |
| Escala | Índice relativo 0-100 dentro de cada grupo de comparación (no volúmenes de búsqueda) |

Cada comparación tiene su propio identificador (`N01-C1`, `N01-C2`, `N01-V1`, …) porque **los índices de grupos distintos no son comparables entre sí**: cada grupo se normaliza a su propio máximo = 100.

## 2. Resumen ejecutivo

1. **La búsqueda de YouTube en español premia el nombre propio, no la frase larga.** Casi todas las consultas del tipo "Historia de X" o "Qué pasó con X" devuelven 0 o ruido; en cambio `Nokia` (86), `Kodak` (60), `Windows XP` (83), `Consolas retro` (30) o `Dark web` (80) tienen series limpias y estables. Es el hallazgo más importante para el plan de contenidos: los títulos pueden ser narrativos, pero la demanda medible está en el término corto.
2. **Cinco nichos concentran la demanda real y sostenida:** N09 Tecnología olvidada (Windows XP 82,6; Windows Phone 37,6), N03 Inteligencia artificial (IA 77,9; AGI 53,2), N04 Misterios históricos (Imperio romano 64,7; Egipto antiguo 37,4), N02 Historias de internet (Dark web 79,7; Lost media 39,2) y N01 Historias empresariales (Nokia 86,1; Kodak 60,2).
3. **Tres nichos tienen demanda baja o nula en YouTube:** N08 Psicología (salvo `psicologia` genérico y `Dopamina`, esta última contaminada por un artista), N10 Estafas (solo Theranos y Enron) y N05 Ingeniería (solo NEOM).
4. **Dos nichos tienen un evento reciente que distorsiona la serie:** N10 Theranos (+418 % en 90 días, estreno audiovisual) y N07 Consolas retro (+181 %, pico en 2026-Q4), igual que N04 Arqueología (+185 %). Son picos de actualidad, no necesariamente tendencia estructural.
5. **N06 Geopolítica es el nicho con mejor combinación de volumen y crecimiento** (49 de media, +36,5 % en 90 días, serie creciente desde 16 en 2021).

## 3. Resultados por nicho

Escala: `media` = índice medio de los últimos 12 meses dentro del grupo; `var90` = variación entre los 90 días recientes y los 90 anteriores (null si la base es 0); `%0` = porcentaje de observaciones en cero (ruido). Pico y fechas en formato ISO.

### N01 — Historias empresariales
| Término | media | var90 % | pico | fecha pico | %0 | tendencia | calidad |
|---|---|---|---|---|---|---|---|
| Historia de Nokia | 2,5 | -79,4 | 100 | 2026-07 | 92,5 | Decreciente | baja |
| Qué pasó con BlackBerry | 0 | null | 0 | — | 100 | Datos insuficientes | insuficientes |
| Historia de McDonald's | 54,5 | -24,6 | 90 | 2026-04 | 11,3 | Decreciente | alta |
| Por qué quebró Kodak | 0 | null | 0 | — | 100 | Datos insuficientes | insuficientes |
| Qué pasó con Blockbuster | 1,1 | null | 56 | 2026-05 | 98,1 | Datos insuficientes | baja |
| *Nokia* (variante) | 86,1 | -8,7 | 100 | 2026-07 | 0 | Estable | alta |
| *Kodak* (variante) | 60,2 | +15,3 | 87 | 2026-11 | 0 | Creciente | alta |
| *Blockbuster* (variante) | 19,3 | -5,5 | 25 | 2026-03 | 0 | Estable | alta |
| *BlackBerry* (variante) | 12,3 | +10,3 | 20 | 2026-11 | 0 | Creciente | alta |
| *McDonald’s* (variante) | 2,3 | -9,1 | 3 | 2025-12 | 0 | Estable | alta |

Lectura: la única frase larga que funciona es **"Historia de McDonald's"** (54,5), y sus consultas relacionadas lo confirman (`la historia de mcdonald's` = 100, `historia de ronald mcdonald's` = 24). El resto de marcas solo tiene datos como término suelto. Geografía: Perú, Argentina y México para la historia de Nokia; señales de España para Kodak/McDonald's.

### N02 — Historias de internet
| Término | media | var90 % | pico | fecha pico | %0 | tendencia | calidad |
|---|---|---|---|---|---|---|---|
| Lost media | 39,2 | -10,5 | 70 | 2026-05 | 0 | Decreciente | alta |
| Misterios de internet | 1,0 | +8,3 | 2 | 2026-11 | 5,7 | Estable | alta |
| Dark web | 79,7 | -9,7 | 100 | 2026-02 | 0 | Estable | alta |
| Cicada 3301 | 5,2 | +27,9 | 10 | 2026-09 | 0 | Creciente | alta |
| Internet antiguo | 0,3 | +152,8 | 2 | 2026-11 | 77,4 | Creciente | baja |
| *lost media* (variante) | 33,6 | -10,3 | 60 | 2026-05 | 0 | Decreciente | alta |
| *deep web* (variante) | 44,8 | +24,6 | 100 | 2026-11 | 0 | Creciente | alta |
| *cicada 3301* (variante) | 4,6 | +21,7 | 9 | 2026-09 | 0 | Creciente | alta |

Lectura: `Dark web` es el término más buscado del nicho pero su interés es global y multilingüe (consultas en hindi, portugués, alemán), no específicamente hispanohablante. **Lost media** sí tiene geografía hispanohablante clara (Chile 100, Argentina 75, Perú 71, Paraguay 69, México 66) y consultas en aumento con formato de meme (`you found lost media`). Cicada 3301 muestra constancia con picos relacionados con documentales.

### N03 — Inteligencia artificial
| Término | media | var90 % | pico | fecha pico | %0 | tendencia | calidad |
|---|---|---|---|---|---|---|---|
| Agentes IA | 7,3 | +83,6 | 16 | 2026-11 | 0 | Creciente | alta |
| Inteligencia artificial | 77,9 | +28,5 | 100 | 2026-11 | 0 | Creciente | alta |
| Burbuja IA | 0,7 | +495,8 | 4 | 2025-12 | 47,2 | Creciente | media |
| AGI | 53,2 | +3,8 | 95 | 2026-09 | 0 | Estable | alta |
| Automatización IA | 0,2 | +766,7 | 1 | 2026-01 | 75,5 | Creciente | baja |
| *chatgpt* (variante) | 58,6 | +14,2 | 100 | 2026-09 | 0 | Creciente | alta |

Lectura: nicho con la mayor demanda absoluta y crecimiento. Ojo: la serie de `AGI` está contaminada por consultas en kannada (`idre nemmadi agi irbeku` = 95) y por marcas (`agi astra` +3.700 %, `agi inc` +2.550 %), por lo que **no mide el interés por la IA general**. `Burbuja IA` y `Automatización IA` son narrativas emergentes con volumen todavía mínimo. Geografía: España 100, Cuba 100 (IA), Colombia, Perú, Chile.

### N04 — Misterios históricos
| Término | media | var90 % | pico | fecha pico | %0 | tendencia | calidad |
|---|---|---|---|---|---|---|---|
| Civilizaciones perdidas | 2,0 | +34,3 | 5 | 2026-11 | 39,6 | Creciente | media |
| Atlántida | 15,4 | -18,9 | 24 | 2026-07 | 0 | Decreciente | alta |
| Egipto antiguo | 37,4 | -4,1 | 58 | 2026-07 | 0 | Estable | alta |
| Arqueología | 20,2 | +185,1 | 100 | 2026-10 | 0 | Creciente | alta |
| Imperio romano | 64,7 | +12,6 | 84 | 2026-08 | 0 | Creciente | alta |

Lectura: el nicho más sólido después de N03 en términos de demanda media. `Imperio romano` y `Egipto antiguo` son el núcleo estable; `Arqueología` saltó de 12 a 54 en 2026-Q4 (efecto noticia) y sus consultas relacionadas apuntan a documental (`egipto documental`, `arqueología prohibida`, `museo de arqueología`). Geografía: España, Cuba, Honduras (Atlántida), Perú, Chile, Argentina.

### N05 — Ingeniería y megaconstrucciones
| Término | media | var90 % | pico | fecha pico | %0 | tendencia | calidad |
|---|---|---|---|---|---|---|---|
| Megaproyectos | 1,8 | +3,8 | 3 | 2026-01 | 0 | Estable | alta |
| Megaconstrucciones | 3,6 | -1,1 | 5 | 2025-12 | 0 | Estable | alta |
| NEOM | 21,3 | +53,6 | 100 | 2026-09 | 0 | Creciente | alta |
| Ciudades abandonadas | 0,7 | +170,8 | 2 | 2025-12 | 34,0 | Creciente | media |
| Ingeniería extrema | 0 | null | 0 | — | 100 | Datos insuficientes | insuficientes |

Lectura: **solo NEOM tiene volumen**. `Megaconstrucciones` está dominado por la serie de televisión (`megaconstrucciones discovery` = 100, `megaconstrucciones discovery español` = 92), lo que indica un formato ya validado y con audiencia propia. Geografía dispersa: España, Venezuela, Panamá, Costa Rica; NEOM en Bangladés, Arabia Saudí, Tanzania (y confusión con fútbol: `al hilal vs neom sc`).

### N06 — Geopolítica y economía
| Término | media | var90 % | pico | fecha pico | %0 | tendencia | calidad |
|---|---|---|---|---|---|---|---|
| Crisis económica | 2,9 | +11,2 | 5 | 2026-03 | 1,9 | Creciente | alta |
| Economía mundial | 0,8 | -36,8 | 4 | 2026-03 | 62,3 | Decreciente | baja |
| Geopolítica | 49,0 | +36,5 | 100 | 2026-01 | 0 | Creciente | alta |
| Deuda mundial | 0 | -100 | 2 | 2026-07 | 98,1 | Datos insuficientes | insuficientes |
| Guerra comercial | 3,6 | -19,3 | 9 | 2026-03 | 0 | Decreciente | alta |
| *economia global* (variante) | 21,9 | +24,9 | 61 | 2026-03 | 39,6 | Creciente | media |
| *geopolitica mundial* (variante) | 39,9 | +23,2 | 100 | 2026-03 | 13,2 | Creciente | alta |

Lectura: `Geopolítica` pasó de 16 (2021) a 71 (2025) y se mantiene sobre 50: es el término con la serie más larga de crecimiento sostenido de toda la investigación. Sus relacionados son de nicho puro (`canal geopolítica`, `geopolítica do brasil`, `geopolítica do irã` +500 %). Geografía: España 100, Brasil 94, Angola 89, Portugal, Mozambique, Uruguay.

### N07 — Historias de videojuegos
| Término | media | var90 % | pico | fecha pico | %0 | tendencia | calidad |
|---|---|---|---|---|---|---|---|
| Videojuegos cancelados | 0,3 | -86,5 | 8 | 2026-08 | 92,5 | Decreciente | baja |
| Historia de los videojuegos | 12,2 | +38,9 | 20 | 2026-12 | 1,9 | Creciente | alta |
| Misterios de videojuegos | 0,2 | null | 5 | 2026-12 | 94,3 | Datos insuficientes | baja |
| Consolas retro | 30,1 | +181,1 | 100 | 2026-10 | 0 | Creciente | alta |
| Desarrollo de videojuegos | 10,8 | +5,7 | 24 | 2026-10 | 13,2 | Estable | alta |
| *game dev* (variante) | 76,7 | +16,1 | 100 | 2026-10 | 0 | Creciente | alta |

Lectura: el nicho tiene dos motores: **Consolas retro** (enorme salto 2026-Q3 → Q4) y **game dev** (76,7), este último en inglés y con más demanda que cualquier término en español. `Historia de los videojuegos` crece de forma ordenada (+38,9 %). Geografía: Cuba, Argentina, España, Chile, México.

### N08 — Psicología y comportamiento humano
| Término | media | var90 % | pico | fecha pico | %0 | tendencia | calidad |
|---|---|---|---|---|---|---|---|
| Dopamina | 36,4 | -17,8 | 100 | 2026-01 | 0 | Decreciente | alta |
| Procrastinación | 1,0 | -8,3 | 1 | 2025-12 | 3,8 | Estable | alta |
| Manipulación psicológica | 0 | null | 0 | — | 100 | Datos insuficientes | insuficientes |
| Adicción al celular | 0 | null | 0 | — | 100 | Datos insuficientes | insuficientes |
| Psicología humana | 0 | null | 0 | — | 100 | Datos insuficientes | insuficientes |
| *psicologia* (variante) | 28,4 | +1,1 | 39 | 2026-05 | 0 | Estable | alta |

Lectura: el nicho es el más débil de los diez en su formulación literal. Además **`Dopamina` no mide el concepto psicológico**: sus consultas principales son `dopamina peso` (100) y `dopamina peso pluma` (98), es decir, el artista. `psicologia` genérico sí tiene demanda (28,4) pero es un término de estudiante/profesional, no de documental narrativo. No se recomienda entrar sin reformular todos los términos.

### N09 — Tecnología olvidada
| Término | media | var90 % | pico | fecha pico | %0 | tendencia | calidad |
|---|---|---|---|---|---|---|---|
| Windows Phone | 37,6 | -18,0 | 50 | 2026-07 | 0 | Decreciente | alta |
| Tecnología retro | 0 | null | 0 | — | 100 | Datos insuficientes | insuficientes |
| Obsolescencia programada | 0,8 | +8,3 | 2 | 2026-02 | 22,6 | Estable | media |
| Teléfonos antiguos | 0,5 | +1416,7 | 3 | 2026-11 | 62,3 | Creciente | baja |
| Windows XP | 82,6 | -8,3 | 100 | 2026-07 | 0 | Estable | alta |
| *windows xp* (variante) | 82,6 | -8,3 | 100 | 2026-07 | 0 | Estable | alta |

Lectura: **el nicho con la demanda más alta y más estable de los diez** en términos absolutos de YouTube: Windows XP 82,6 durante 12 meses, con serie de 5 años que baja lentamente (96 → 59). Es demanda de nostalgia, no de noticia. Consultas asociadas: `windows xp sound`, `windows xp startup sound`, `error windows xp`, `bliss windows xp` +60 %, `windows xp 2026`. Windows Phone mantiene 37,6 pero decrece. Geografía no capturada para este nicho (ver limitaciones).

### N10 — Estafas y fraudes empresariales
| Término | media | var90 % | pico | fecha pico | %0 | tendencia | calidad |
|---|---|---|---|---|---|---|---|
| Estafas piramidales | 0 | null | 0 | — | 100 | Datos insuficientes | insuficientes |
| Esquema Ponzi | 0,1 | null | 2 | 2026-01 | 88,7 | Datos insuficientes | baja |
| Fraudes financieros | 0 | null | 0 | — | 100 | Datos insuficientes | insuficientes |
| Theranos | 18,7 | +418,4 | 100 | 2026-10 | 0 | Creciente | alta |
| Enron | 13,1 | +11,8 | 21 | 2026-12 | 0 | Creciente | alta |

Lectura: el nicho no funciona por conceptos (`estafa`, `fraude`, `Ponzi`) sino **por empresas y personajes**: Theranos (+418 %, pico en 2026-Q4, consultas `elizabeth theranos` = 100, `documentary theranos` = 55) y Enron (`enron scandal` = 100, `the smartest guys in the room` = 59). Es un nicho de "caso", no de "categoría".

## 4. Tabla resumen de los diez nichos

| ID | Nicho | Demanda (mejor término, índice) | Tendencia dominante | Datos suficientes | Atractivo para videos largos (juicio) |
|---|---|---|---|---|---|
| N09 | Tecnología olvidada | 82,6 (Windows XP) | Estable/Decreciente lento | 3 de 5 términos | Muy alto: demanda alta y constante |
| N03 | Inteligencia artificial | 77,9 (Inteligencia artificial) | Creciente | 3 de 5 | Muy alto, pero saturado y de ciclo rápido |
| N02 | Historias de internet | 79,7 (Dark web) / 39,2 (Lost media) | Estable + emergente | 4 de 5 | Alto si se enfoca en lost media hispano |
| N04 | Misterios históricos | 64,7 (Imperio romano) | Creciente | 5 de 5 | Alto: el nicho más completo en datos |
| N01 | Historias empresariales | 86,1 (Nokia) / 60,2 (Kodak) | Estable/Creciente | 3 de 5 (con variantes) | Alto con nombres propios, bajo con frases |
| N06 | Geopolítica y economía | 49,0 (Geopolítica) | Creciente sostenido | 3 de 5 | Alto, exige rigor y actualidad |
| N07 | Historias de videojuegos | 30,1 (Consolas retro) / 76,7 (game dev) | Creciente con picos | 3 de 5 | Medio-alto, depende del idioma del término |
| N10 | Estafas y fraudes | 18,7 (Theranos) | Creciente por caso | 2 de 5 | Medio: funciona por casos concretos |
| N05 | Ingeniería y megaconstrucciones | 21,3 (NEOM) | Creciente | 2 de 5 | Medio-bajo: solo NEOM tiene volumen |
| N08 | Psicología y comportamiento | 28,4 (psicologia) | Estable | 1 de 5 (sin variantes 0) | Bajo: términos sin demanda o contaminados |

## 5. Principales descubrimientos

1. **El "efecto frase larga":** las consultas de más de tres palabras en español casi nunca superan índice 5 en YouTube (N01, N08, N10). La excepción es `Historia de McDonald's` (54,5): el nombre de marca con alto volumen cultural sí sostiene la frase.
2. **Los índices altos absolutos del estudio están en N09 (Windows XP) y N01 (Nokia, Kodak)**: nostalgia tecnológica y quiebras de marca. Son series de 12 meses sin apenas ceros: datos de máxima calidad.
3. **Los crecimientos más fuertes son de eventos, no de estructura:** Arqueología +185 % (N04), Consolas retro +181 % (N07), Theranos +418 % (N10), Ciudades abandonadas +171 % (N05), Teléfonos antiguos +1.417 % pero con 62 % de ceros (N09).
4. **Geopolítica es el único término con crecimiento sostenido de cinco años** (16 → 71 → 65, media 53,5) sin depender de un pico.
5. **Los nichos de "caso" (N10) y de "producto" (N05) solo tienen datos en el nombre propio** (Theranos, NEOM), mientras los de "categoría" (N04) funcionan en todos sus términos.
6. **Contaminación semántica detectada** en: `Dopamina` (artista peso pluma), `AGI` (kannada y marcas AGI Astra/AGI Inc), `NEOM` (fútbol Al Hilal), `Atlántida` (Banco Atlántida), `Arqueología` (Minecraft), `Windows Phone` (Windows on Phone). Cualquier análisis posterior debe filtrar estas consultas.

## 6. Subnichos emergentes que merecen más investigación

| Subnicho | Origen (nicho) | Evidencia | Por qué merece atención |
|---|---|---|---|
| Lost media hispanohablante | N02 | geo Chile/Argentina/Perú/México; `you found lost media` en aumento puntual | Demanda geográficamente hispana y consultas con formato de comunidad |
| Deep web narrativa | N02 | `deep web` 44,8 y +24,6 %; `deep web deutsch` +60 % | Crece mientras `Dark web` se estanca |
| Cicada 3301 y criptografía/puzzles | N02 | 5,2 estable; `voynich manuscript` +130 % | Comunidad pequeña pero muy fiel, encaja con videoensayo |
| Historia de McDonald's / Ronald | N01 | `la historia de mcdonald's` 100; `historia de ronald mcdonald's` 24; `la historia del payaso de mcdonald's` 15 | Única frase larga del nicho con demanda real |
| Quiebras tecnológicas (Kodak, Nokia, BlackBerry) | N01 | Kodak 60,2 y +15,3 %; Nokia 86,1 | Demanda de nombres propios con relato cerrado |
| Agentes de IA | N03 | 7,3 con +83,6 % y serie 4 → 13 | Términos aún pequeños pero de crecimiento más alto del nicho |
| Burbuja IA como tema económico | N03 | +495,8 %, `la burbuja de la ia` 100 | Narrativa de actualidad con recorrido documental |
| Arqueología / descubrimientos | N04 | +185 %, pico 2026-10, consultas `arqueología prohibida`, `museo de arqueología` | Pico reciente y demanda hispana amplia |
| NEOM y megaproyectos saudíes | N05 | 21,3 y +53,6 %, serie 15 → 28 | Único término del nicho con demanda creciente |
| Consolas retro y mini consolas | N07 | 30,1 y +181 %; `consolas mini retro` 30 | Pico fuerte y formato de catálogo |
| Game dev / desarrollo de videojuegos | N07 | `game dev` 76,7; `ingenieria en desarrollo de videojuegos` aumento puntual | Demanda en inglés muy superior a la española |
| Thermianos y fraudes con documental | N10 | Theranos +418 %; `documentary theranos` 55; `a24 theranos` aumento puntual | Efecto de estreno audiovisual: ventana de oportunidad |
| Enron y cine/televisión | N10 | `the smartest guys in the room` 59; `bigger than enron` +200 % | Demanda mezclada con cultura pop |

## 7. Limitaciones

1. **Índices relativos, no volúmenes.** Google Trends devuelve 0-100 dentro de cada grupo de comparación. Dos términos de grupos distintos no se pueden comparar por su índice (por eso cada término tiene `comparacion_id`).
2. **Búsqueda de YouTube ≠ audiencia de YouTube.** Mide búsquedas dentro de YouTube, no visualizaciones, retención ni RPM. Un índice alto no implica que un video largo funcione; solo que hay gente buscando el tema.
3. **Redondeo a cero y valores "<1".** La API devuelve los valores ya redondeados, por lo que los términos pequeños aparecen como 0 aunque tengan actividad. En los CSV se conservan como 0 (valor original de la API), y el porcentaje de ceros permite detectar la falta de señal.
4. **Granularidad reducida por volumen de sesión.** La serie temporal original de Trends es semanal (53 puntos en 12 meses, 261 en 5 años). En `03_series_temporales.csv` se guardan medias trimestrales derivadas de esas semanas, etiquetadas como `trimestre`. Los valores semanales originales no se incluyen en esta entrega; la URL de cada comparación está en `07_metadatos.json` para reexportarlos en un clic.
5. **Interest geográfico incompleto.** `04_interes_geografico.csv` cubre N01–N07. Para N08, N09 y N10 los mapas de interés devolvieron mayoritariamente países sin datos (`hasData = false`) o índices 0, y se omitieron para no aportar ruido.
6. **Temas relacionados no disponibles en modo comparación.** Con 5 términos por consulta la API solo expone consultas relacionadas; los "temas" (entidades) exigen consultas individuales. Por eso `05_consultas_relacionadas.csv` contiene únicamente `categoria = consulta`.
7. **Consultas en aumento sin porcentaje.** Trends etiqueta muchos términos como "Aumento puntual" (breakout) sin cifra; en el CSV aparecen con `crecimiento_porcentual = null` y `aumento_puntual = true`.
8. **Variantes no siempre informativas.** Cuando la variante solo cambia mayúsculas o tildes, el resultado es idéntico al original (la búsqueda no distingue), y así se anota en `observaciones`.
9. **Periodo 12 meses parcial.** El último punto de la serie (diciembre de 2026) corresponde al mes en curso y está incompleto; se marcó `periodo_parcial` cuando la API lo indicó y se excluyó de los cálculos de medias.
10. **Errores puntuales de la API.** Se registraron respuestas 429 (límite de peticiones) en dos consultas; se reintentaron con espera y se completaron sin huecos, pero el detalle está en `07_metadatos.json`.

## 8. Términos que requieren validación con vidIQ

Estos términos tienen índice suficiente en Google Trends pero deben cruzarse con rendimiento real (retención, CTR, competencia) antes de decidir:

1. `Windows XP` y `Windows Phone` (N09): demanda alta pero ¿existe oferta de videos largos en español con buena retención?
2. `Inteligencia artificial` y `AGI` (N03): nicho saturado y con ciclo de noticia semanal.
3. `Dark web` y `lost media` (N02): confirmar cuánto de ese interés es en español y cuánto en inglés/hindi.
4. `Imperio romano`, `Egipto antiguo` y `Arqueología` (N04): validar saturación de documentales existentes.
5. `Nokia`, `Kodak` y `Historia de McDonald's` (N01): comprobar formato ganador (minidocumental vs videoensayo).
6. `Geopolítica` (N06): medir competencia de canales de análisis y frecuencia de publicación.
7. `Consolas retro` y `game dev` (N07): validar el conflicto de idioma (español vs inglés).
8. `Theranos` y `Enron` (N10): detectar si el pico es estreno único y cuándo decae.
9. `psicología` (N08): confirmar si el público que busca es de estudio (no de documental).
10. `NEOM` (N05): validar si el interés es informativo o de fútbol (Al Hilal).

## 9. Archivos de la entrega

| Archivo | Contenido |
|---|---|
| `01_resumen_nichos.md` | Este informe |
| `02_resumen_terminos.csv` | Una fila por término y periodo: 15 filas por nicho, 150 en total |
| `03_series_temporales.csv` | Serie trimestral por término y comparación (12 meses, 5 años y variantes): 289 filas |
| `04_interes_geografico.csv` | Top 10 de países por término (N01–N07): 271 filas |
| `05_consultas_relacionadas.csv` | Consultas principales y en aumento por término: 215 filas |
| `06_oportunidades_contenido.csv` | 60 ideas de video (6 por nicho) con evidencia y confianza |
| `07_metadatos.json` | Configuración, 30 comparaciones con URL, variantes probadas, errores y trazabilidad |
| `08_datos_originales/` | Procedimiento de reexportación de los CSV originales y peticiones exactas por comparación |

Recuento: 10 nichos, 100 términos analizados (50 principales + 50 variantes), 30 grupos de comparación,
72 términos con datos suficientes (38 principales y 34 variantes) y 12 términos principales sin datos.

**Empaquetado:** el ZIP `google_trends_investigacion_youtube.zip` no se pudo generar porque el entorno de
trabajo no permite ejecutar comandos de compresión. Los ocho archivos están disponibles por separado y se
descargan individualmente desde la lista de artefactos.


