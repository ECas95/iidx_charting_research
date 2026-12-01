# Datos

El corpus histórico, conservado fuera de Git, es un JSONL de 25.509 registros extraídos de un visor. Los informes previos registran 2.727 rutas de canciones y 16.663 combinaciones ruta+dificultad tras deduplicar vistas 1P/2P: 8.846 SP y 7.817 DP.

Campos: url, title, artist, genre, bpm, difficulty, level, notes, lastMeasure, sp, dp, ln, tc, c1, c2, hcn. El análisis inicial se centra en SP. Deduplicar vistas solo tras comprobar igualdad de datos; no identificar versiones distintas únicamente por título.

El decodificador histórico aceptó 8.653 SP (7.770 con nivel), con 182 errores y 11 discrepancias de conteo. Una auditoría exploratoria de valores null recuperó 23 casos, no incorporados a las estadísticas posteriores. Se requiere validación independiente de posiciones y duraciones.

## Política de datos
No se incluyen archivos originales, charts completos, audio, keysounds, imágenes ni PDFs de terceros sin autorización. Publicar únicamente documentación original, ejemplos sintéticos, estadísticas agregadas y código cuya procedencia/licencia se haya revisado. Mantener datasets locales autorizados en datasets/raw/; anotar hash SHA-256, fecha, esquema, filtros, cobertura y versión del parser. Los datos de origen no son automáticamente abiertos por estar accesibles en web.
