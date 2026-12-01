# Gramática rítmica

Para BPM constante, una negra dura 60000/BPM ms. Una subdivisión n por compás 4/4 dura 240000/(BPM·n) ms. A 130 BPM, una semicorchea dura ~115,38 ms; a 174 BPM, ~86,21 ms. Una fusa a 87 BPM equivale temporalmente a una semicorchea a 174 BPM.

Conservar subdivisión, acento, síncopa, swing, polirritmia y desplazamientos deliberados (zure). No cuantizar automáticamente a semicorcheas; una posición fuera de esa rejilla puede ser una subdivisión musical legítima (p. ej. tresillo).

Mantener coordenadas métricas racionales y mapa de tempo; PPQ entero es una elección de almacenamiento y puede no representar todas las fracciones. Convertir a segundos integrando cada tramo de tempo y stops si existen. No usar BPM mínimo o máximo como sustituto del BPM inicial.

Los datos reconstruidos visualmente pueden omitir offsets pequeños; distinguir precisión de fuente y desviaciones expresivas. Los resultados a BPM constante no se extrapolan sin validación a charts con SOF-LAN.

Referencias de ejemplos y teoría: [IIDX.org](https://iidx.org/theory/basic_music_theory), [TexTage](https://textage.cc/libscore/index.html).
