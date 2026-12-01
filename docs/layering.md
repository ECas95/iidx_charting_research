# Layering, ejes y motivos

Una capa geométrica es una hipótesis sobre un conjunto coherente de ataques. Puede ser una trayectoria, un eje periódico, una alternancia, un motivo rítmico o un grupo residual. No equivale automáticamente a una voz instrumental.

## Descomposición
Detectar candidatos compatibles; asignar notas a capas con cobertura, continuidad, periodicidad y complejidad explícitas. Permitir etiquetas superpuestas para detección, pero no doble asignación del mismo ataque cuando se busca una partición. Comparar soluciones mediante set packing ponderado, programación dinámica o búsqueda; no asumir que una solución es única.

Los resultados históricos indican que escaleras y trills embebidos en acordes, trayectorias simultáneas y ejes periódicos ocurren más frecuentemente que en referencias aleatorias condicionadas. Véase [resultados](../research/empirical-findings.md).

## Ciclo de vida
Nacimiento → continuación → transformación → suspensión → reaparición → terminación. La ausencia de un detector positivo no implica silencio real. La conservación de periodo, fase y posición proporciona evidencia parcial de identidad de capa.

## Motivos
Comparar ritmo relativo y tamaño de acordes; clasificar repetición exacta, mirror, desplazamiento, permutación fija y otras modificaciones. Una firma idéntica no demuestra identidad musical. Evaluar relaciones a distintas escalas y contrastar con motivos distantes de la misma canción.

## Próximos experimentos
Optimización global con cobertura y penalización de fragmentación; evaluación sintética con verdad conocida y fragmentos anotados; referencias con múltiples semillas y remuestreo por canción; continuidad a través de interrupciones y cambios de tempo.
