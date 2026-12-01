# Registro de resultados empíricos históricos

Estos resultados se transcriben de informes de investigación anteriores; no se han reejecutado al crear el repositorio. No son estadísticas oficiales ni demuestran causalidad. Las muestras y definiciones cambian entre estudios. La reproducción requiere recuperar los scripts y los datos autorizados, fijar hashes y resolver diferencias de parser.

## E07 — Corpus, acordes y patrones locales

8.846 SP únicos tras deduplicación; 8.653 aceptados por el parser de referencia, 7.770 con nivel. Rechazados: 182 errores y 11 discrepancias de conteo. Las cifras siguientes se refieren al subconjunto analizado.

| Niveles | Acordes dobles mismo color | Acordes dobles adyacentes | Presencia de tecla 1 en dobles |
|---|---:|---:|---:|
| 1–4 | 79,54% | 1,26% | 53,26% |
| 5–6 | 76,59% | 0,96% | 55,79% |
| 7–9 | 68,28% | 2,12% | 54,26% |
| 10–12 | 60,87% | 6,19% | 42,96% |

1.098.621 acordes dobles en total; referencia combinatoria uniforme: mismo color 9/21=42,86%, adyacentes 6/21=28,57%, tecla 1 6/21=28,57%. La referencia uniforme ignora frecuencias marginales, acentos y otras restricciones. En niveles 10–12, 703.015 dobles; los pares 1+7, 1+5 y 1+3 representan 8,95%, 8,86% y 8,53%.

En 1.424.539 ventanas de tres eventos de teclado con gaps ≤24 pulsos (96 PPQ), la proporción de ventanas mixtas con acordes aumenta hasta 76,72% en nivel 12, frente a 0,91% en nivel 2. La alternancia entre zonas 1–3 y 4–7 en pares consecutivos de teclas individuales rápidas alcanza 66,59% en nivel 5 y 53,48% en nivel 12. Zonas fijas no equivalen a manos reales.

## E08 — Frases, anclas y escalado

Segmentación greedy de bloques rápidos (gap ≤24 pulsos, mínimo 3 eventos): 1.997.727 eventos; el porcentaje de cobertura por acordes pasa de 3,43% (1–4) a 31,37% (10–12); trill de 14,35% a 3,08%. La segmentación exclusiva introduce sesgos; no comparar directamente con detectores multilabel.

| Pares | n | Mediana timing conservado | Mediana carril+timing conservado | Expansión temporal (mediana) |
|---|---:|---:|---:|---:|
| B→N | 775 | 96,89% | 40,32% | 50,81% |
| N→H | 2459 | 98,87% | 48,81% | 35,27% |
| H→A | 2453 | 99,51% | 57,67% | 17,52% |
| A→L | 254 | 99,63% | 74,44% | 9,79% |

5.941 pares, misma ruta de canción, longitud de compás y mapa tc compatibles. La expansión temporal expresa la fracción de tiempos de la dificultad superior que son nuevos. Verificar denominadores exactos y tratamiento de scratch en script antes de usar como benchmark. Conservación de carril entre tiempos compartidos superior a una referencia de permutación fija. Los resultados no implican que una dificultad se produzca copiando otra.

En 5.182 charts alineados, frecuencia de tecla 1 en pulsos de negra vs fuera del pulso (10–12): 26,98% vs 10,41%. Simultaneidad de scratch con teclado: 37,62% (1–4) y 79,15% (10–12). Son asociaciones geométricas, no identificación de instrumentos o digitaciones.

## E09 — Motivos, escaleras embebidas, scratch y CN

Comparación de 262.346 pares elegibles de compases adyacentes estándar; mínimo cuatro eventos y tres carriles distintos. Con firmas idénticas de tiempos relativos y tamaños de acordes, la proporción de pares que admite una transformación fija (exacta, mirror, desplazamiento o permutación) es:

| Niveles | Adyacentes con firma igual | Transformación fija | Control distante ≥8 compases |
|---|---:|---:|---:|
| 1–4 | 3633 | 56,87% | 44,73% |
| 5–6 | 9875 | 46,08% | 26,09% |
| 7–9 | 11790 | 37,13% | 21,43% |
| 10–12 | 11203 | 26,03% | 15,10% |

Escaleras: trayectorias monotónicas adyacentes de al menos cuatro eventos con gap ≤24 pulsos. En 10–12, cobertura de eventos rápidos por escaleras puras 3,59%, embebidas en acordes 15,33%, unión 18,89%. En ventanas exactas de cuatro eventos, 67.850 escaleras embebidas frente a 12.348,63 esperadas con selección independiente condicionada por tamaño de acorde y fase on/off-beat (5,49×). Las ventanas se solapan y las referencias no preservan todas las dependencias.

CN: 1.983 charts con fragmentos de CN de teclado; ataques interiores estrictos con exactamente un carril sostenido y uno libre, 36.201 casos en 10–12, 29,76% en la misma zona fija. Semántica de flags y unión de fragmentos pendiente. No inferir dedos realmente utilizados.

Scratch: en niveles 10–12, tecla 1 en evento individual inmediatamente posterior a acorde doble fuera de pulso, gap ≤24: 5,3% con scratch central (n=4.219) vs 9,5% sin scratch (n=95.241). No emparejado por canción, BPM y acorde exacto.

## E10 — Chordstreams multilabel y ejes periódicos

Ventanas de cuatro eventos consecutivos de teclado con gap ≤24; chordstream = bloque ≥8 eventos, ≥50% acordes. Trill estricto A/B/A/B con ausencia de tecla opuesta; las trayectorias compatibles no comparten el mismo ataque. Referencia: barajar máscaras dentro de chart/tamaño/fase métrica (96,48,24,otras), una semilla.

En niveles 10–12: 169.235 ventanas dentro de chordstreams de 1.536 charts. Ventanas con dos trayectorias compatibles: 2.858 observadas vs 283 barajadas (10,10×; 1,69% de ventanas). Escaleras 24.484 vs 6.196; trills 38.723 vs 14.180; dos escaleras 1.966 vs 56; stair+trill 1.070 vs 92. No es separación instrumental ni demostración de técnica de ejecución.

Ejes: ataques periódicos cada 48 o 96 pulsos, ≥4, actividad secundaria en al menos la mitad de huecos y dos carriles secundarios distintos.

| Nivel | Ejes observados | Referencia barajada | Longitud media observada | Residual con stair o trill |
|---|---:|---:|---:|---:|
| 1–4 | 620 | 341 | 9,00 | 0 |
| 5–6 | 5186 | 2563 | 8,98 | 30 |
| 7–9 | 23441 | 13244 | 8,88 | 1219 |
| 10–12 | 80089 | 39495 | 7,49 | 20743 |

En 10–12, 25,90% de ejes con stair o trill residual vs 12,54% de la referencia. Los ejes y ventanas pueden solaparse; no son muestras independientes.

## E11 — Separación global

Informe y artefactos completos no incorporados. Registrar como investigación parcial; no atribuir resultados numéricos sin recuperar fuentes.

## E12 — Persistencia de ejes y pacing

4.609 SP con nivel y compases estándar para continuidad de ejes. Definición por compás: periodo de negra/corchea; ≥75% de ataques esperados, ≥75% de ataques del carril periódicos, actividad secundaria entre ≥2 ataques. Comparar mismo periodo y fase con referencia basada en distribuciones de carriles del chart.

| Nivel | Pares adyacentes | Continuidad observada | Referencia | Reaparición tras un compás sin eje | Referencia |
|---|---:|---:|---:|---:|---:|
| 1–4 | 830 | 66,75% | 54,28% | 49,78% | 43,32% |
| 5–6 | 5106 | 73,68% | 60,84% | 65,37% | 53,77% |
| 7–9 | 20702 | 79,61% | 63,71% | 66,88% | 58,99% |
| 10–12 | 51165 | 73,15% | 53,25% | 52,15% | 46,63% |

Para adyacentes 10–12, diferencia +19,90 pp; IC95% histórico +19,19 a +20,60 pp con 1.000 remuestreos agrupados por canción. Para reaparición, n=225/1103/3421/6905 respectivamente. Ausencia de detección no implica silencio.

Pacing: 7.161 charts SP BPM constante con nivel, ventanas de 2 s y paso 0,5 s, intervalo jugable entre primer ataque y último ataque/liberación. Ataques incluyen inicio CN y scratch, no liberación.

| Nivel | n | NPS medio (mediana) | P95 local | Pico | Pico/media |
|---|---:|---:|---:|---:|---:|
| 1–4 | 1006 | 3,09 | 4,50 | 5,50 | 1,75 |
| 5–6 | 1552 | 4,75 | 6,82 | 8,00 | 1,64 |
| 7–9 | 2090 | 7,38 | 10,00 | 12,00 | 1,58 |
| 10–12 | 2513 | 11,36 | 15,82 | 18,50 | 1,59 |

Fracción de máximos en último quinto (empates repartidos):

| Nivel | 1 s | 2 s | 4 s |
|---|---:|---:|---:|
| 1–4 | 29,91% | 31,26% | 31,45% |
| 5–6 | 33,23% | 35,46% | 37,36% |
| 7–9 | 35,68% | 38,86% | 40,27% |
| 10–12 | 42,27% | 46,08% | 48,70% |

4.798 pares con BPM igual y diferencia de duración ≤5 s: correlación mediana de Pearson de perfiles relativos B→N 0,506 (258), N→H 0,740 (2141), H→A 0,835 (2159), A→L 0,859 (240). Falta baseline de canciones diferentes emparejadas. El análisis no mide fatiga ni dificultad biomecánica; no generalizar a BPM variable.

## Próximo paso
Recuperar scripts, resultados JSON y documentación original de cada estudio, verificar términos de redistribución, eliminar referencias ajenas al alcance y reproducir. Añadir hash, versión, seeds y resultados de ejecución verificables. No reemplazar resultados históricos si difieren: registrar ambos y explicar el cambio.
