# CN, HCN, BSS y MSS

Charge Note (CN), Hell Charge Note (HCN), Back Spin Scratch (BSS) y Multi-Spin Scratch (MSS) requieren distinguir tipos y semántica de ejecución. Verificar reglas concretas por versión del juego y formato; no reducir todos los tipos a un tap extendido.

Representación propuesta: control, inicio, final, tipo, acciones obligatorias de inicio/final y ocupación. Una liberación no se cuenta como nuevo ataque ordinario en NPS. El note count de una fuente puede incluir extremos puntuables.

## Diseño
Considerar notas sostenidas antes de añadir capas; el recurso ocupado limita digitaciones posibles. Evaluar entradas, notas durante la ocupación y liberación. En particular, scratch combinado con CN exige comprobar técnica, lado y simultaneidad.

## Datos
TexTage contiene c1/c2 y hcn, pero su semántica completa (flags, fragmentos entre compases, extremos y tipos especiales) permanece parcialmente auditada. No inferir que un match de note count valida las duraciones. Reconstruir intervalos, revisar límites de compás y comparar ejemplos con un visor independiente. Separar anomalías de datos de antipatrones reales.
