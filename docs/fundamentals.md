# Charting fundamentals

## Space and events
SP uses seven keys (1–7) and a turntable (S). For analysis, S=0 is an identifier, not an eighth equidistant key. The physical position of the turntable changes between 1P and 2P; this does not imply automatically reversing all chart data. DP requires a different model.

Represent an event as E=(t,K), where t is the exact metrical time and K is the set of simultaneous note onsets. Separate onsets, releases, long-note occupancy and tempo changes. Store absolute time in seconds as a derived property of a tempo map, without replacing the original pulses.

- Onset density: number of note onsets / second.
- Event density: distinct timestamps / second.
- Simultaneity: distribution of the cardinality of K.
- Occupancy: controls held between onset and release.
- Motor density: estimated effort; not equivalent to NPS.

## Three structures
1. Musical: rhythm, accents, motifs and possible sound sources.
2. Geometric: positions, chords, trajectories and layers.
3. Motor: fingers, hands, postures and available transitions.

Do not infer one deterministically from another. A periodic axis may be consistent with a kick drum, but it does not identify an instrument by itself.

## Hierarchy
Event → local pattern → motif → phrase → section → full chart. Metrical boundaries are segmentation candidates, not mandatory pattern boundaries.

## Invariants
Ordered timestamps, valid lanes, positive intervals and occupancy semantics consistent with the note type. Specific format rules must be verified against their documentation. Do not confuse the internal representation with original arcade, BMS or TexTage formats.
