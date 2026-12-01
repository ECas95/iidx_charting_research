# Protocolo de validación

1. Integridad: fijar hash de entrada y commit de parser; auditar deduplicación, conteos, timestamps, posiciones, CN, tempo, stops y compases irregulares. Comparar muestra estratificada con visor o fuente autorizada independiente. Registrar exclusiones.
2. Detectores: ejemplos sintéticos positivos/negativos, límites de compás, acordes, solapamiento y sensibilidad a ventanas y umbrales. Etiquetado humano y acuerdo entre anotadores.
3. Referencias: permutar máscaras de teclas dentro de cada chart condicionando tamaño de acorde y fase; mantener tiempos y scratch cuando corresponda. Comparar también con modelos que preserven autocorrelación y motivos. Varias semillas y remuestreo por canción, no por ventana solapada.
4. Modelos motrices: comparar técnicas y costes, reportar alternativas y errores frente a anotaciones de vídeo. Calibrar parámetros con participantes voluntarios; separar proxies de mediciones fisiológicas.
5. Dificultad: separación train/test por canción; controlar BPM, duración, versión, categoría, gauge y opciones. Comparar con NPS como baseline; evaluar ranking, error y calibración por nivel.
6. Reconstrucción experimental: ocultar carriles de charts de prueba y reconstruir alternativas conservando tiempos, cardinalidad y motivos. Comparar distribución de patrones, transiciones, esfuerzo y revisión ciega. No exigir copia exacta del original.
7. Publicación: cada experimento requiere pregunta, versión de datos, método, denominadores, controles, incertidumbre, limitaciones, código reproducible y resultados. No marcar como replicado hasta ejecutar y verificar.

Criterios de cierre: parser contrastado en posiciones/duraciones; detectores evaluados; reglas con evidencia y excepciones; modelos de flow y dificultad calibrados; validación humana documentada. Los umbrales de aceptación cuantitativos deben fijarse antes de cada experimento.
