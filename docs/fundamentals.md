# Fundamentos de charting

## Espacio y eventos
SP utiliza siete teclas (1–7) y un turntable (S). Para el análisis, S=0 es un identificador, no una octava tecla equidistante. La posición física del scratch cambia entre 1P y 2P; no implica invertir automáticamente todos los datos del chart. DP requiere otro modelo.

Representar un evento como E=(t,K), donde t es tiempo métrico exacto y K el conjunto de ataques simultáneos. Separar ataques, liberaciones, ocupación de notas largas y cambios de tempo. Guardar el tiempo absoluto en segundos como propiedad derivada de un mapa de tempo, sin sustituir los pulsos originales.

- Densidad de ataques: número de notas iniciadas / segundo.
- Densidad de eventos: instantes distintos / segundo.
- Simultaneidad: distribución de cardinalidad de K.
- Ocupación: controles sostenidos entre inicio y final.
- Densidad motriz: esfuerzo estimado; no equivale a NPS.

## Tres estructuras
1. Musical: ritmo, acentos, motivos y posibles fuentes sonoras.
2. Geométrica: posiciones, acordes, trayectorias y capas.
3. Motriz: dedos, manos, posturas y transiciones disponibles.

No inferir una de forma determinista a partir de otra. Un eje periódico puede ser compatible con un kick, pero no identifica un instrumento por sí solo.

## Jerarquía
Evento → patrón local → motivo → frase → sección → chart completo. Las fronteras métricas son candidatos de segmentación, no límites obligatorios de patrones.

## Invariantes
Tiempos ordenados, carriles válidos, intervalos positivos y semántica de ocupación consistente con el tipo de nota. Las reglas concretas de formato deben verificarse con su documentación. No confundir la representación interna con formatos originales de arcade, BMS o TexTage.
