# Atlas de patrones

Notación sintética: cada grupo separado por | es un instante; las cifras dentro de un grupo son simultáneas. Ejemplos inventados, no extractos de charts.

| Familia | Ejemplo | Definición de trabajo |
|---|---|---|
| Stair / kaidan | 1|2|3|4|5 | Trayectoria adyacente monotónica |
| Same-color stair | 1|3|5|7 | Movimiento sobre teclas del mismo color |
| Turning stair | 2|3|4|3|2 | Inversión direccional |
| Spiral | 1|3|5|2|4|6 | Trayectoria cíclica o desplazada; definición dependiente del detector |
| Trill / trémolo | 3|5|3|5 | Alternancia de dos teclas |
| Moving trill | 2|4|2|4|3|5|3|5 | Alternancia que cambia de par |
| Jack / vertical | 4|4|4|4 | Ataques repetidos sobre la misma tecla |
| Double stair | 13|24|35|46 | Acordes con trayectorias paralelas |
| Denim | 135|246|135|246 | Alternancia de acordes entrelazados |
| Axis | 13|4|15|6|17 | Eje recurrente con actividad secundaria |
| Alternating stream | 1|5|2|6|3|7 | Alternancia según una asignación de manos |
| Chordstream | 15|3|26|47|1|35 | Secuencia rápida con acordes |
| Scratch mix | S1|4|6|S3|5 | Scratch combinado con teclado |
| CN mix | hold(3), 1|5|2|7 | Notas durante ocupación sostenida |

Las familias se superponen. Un chordstream puede contener dos escaleras y un eje; no forzar etiqueta exclusiva. Los umbrales (longitud mínima, gap, cardinalidad) son decisiones experimentales, no terminología oficial.

## Transformaciones
Mirror k→8−k; desplazamiento k→k+d si queda en 1–7; permutación fija de las siete teclas; inversión de dirección; extensión; fragmentación; reducción; adición de capas; chordificación; cambio de acentos y sustitución. Separar equivalencia de ritmo, geometría y esfuerzo.

RANDOM (modelo de permutación fija) tiene 7!=5040 posibilidades. Conserva timing, tamaño de acordes, igualdad de carril y scratch; puede destruir escaleras y cambiar distribución manual. No generalizar a modos que usan otras reglas de aleatorización.

## Detectores de referencia
Ventanas de cuatro eventos consecutivos con gaps ≤24 pulsos a 96 PPQ para stair/trill; stair exige paso ±1 constante, trill A/B/A/B y ausencia de la tecla opuesta en los eventos correspondientes. Eje periódico: ≥4 ataques separados 48 o 96 pulsos con notas adicionales en al menos la mitad de huecos y dos carriles secundarios distintos. Ver [resultados](../research/empirical-findings.md).
