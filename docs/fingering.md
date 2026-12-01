# Digitación dinámica (investigación parcial)

Las técnicas 1048, transitional 1048, 2:5, 3:4 y wrist scratch constituyen familias de posturas que deben documentarse con diagramas, vídeos de manos y fuentes especializadas. Los nombres no definen una asignación universal en todas las variantes.

## Modelo propuesto
Estado: dedos asignados, postura de cada mano, recursos ocupados por CN, disponibilidad de scratch, último ataque por dedo y tiempo transcurrido. Enumerar asignaciones factibles por evento, permitir cambios de postura y seleccionar trayectorias mediante programación dinámica o beam search.

Coste candidato: repetición rápida por dedo + desplazamiento + cambio de postura + extensión/acorde incómodo + interacción scratch + acumulación de carga. No son costes medidos; calibrar con anotaciones de jugadores y sensibilidad a parámetros. Rechazar asignaciones físicamente incompatibles solo tras justificar el supuesto.

El mínimo coste modelado no es necesariamente la técnica elegida por un jugador. Conservar alternativas de coste cercano, comparar perfiles de juego y reportar incertidumbre.

## Validación pendiente
Identificar técnicas reales y variantes 1P/2P, dimensiones de hardware, digitación de fragmentos controlados, repetición y descansos, ocupación de CN y scratch. Contrastar predicciones con vídeo de manos y valoraciones de jugadores; no extrapolar directamente datos de piano a IIDX.
