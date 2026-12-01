# Pattern atlas

Synthetic notation: each group separated by | is one timestamp; digits within a group are simultaneous. These are invented examples, not excerpts from original charts.

| Family | Example | Working definition |
|---|---|---|
| Stair / kaidan | 1|2|3|4|5 | Monotonic adjacent-lane trajectory |
| Same-color stair | 1|3|5|7 | Movement across keys of the same color |
| Turning stair | 2|3|4|3|2 | Directional reversal |
| Spiral | 1|3|5|2|4|6 | Cyclic or shifted trajectory; detector-dependent definition |
| Trill / tremolo | 3|5|3|5 | Alternation between two keys |
| Moving trill | 2|4|2|4|3|5|3|5 | Alternation that changes key pair |
| Jack / vertical | 4|4|4|4 | Repeated onsets on the same key |
| Double stair | 13|24|35|46 | Chords with parallel trajectories |
| Denim | 135|246|135|246 | Alternation of interleaved chords |
| Axis | 13|4|15|6|17 | Recurring axis with secondary activity |
| Alternating stream | 1|5|2|6|3|7 | Alternation under a given hand assignment |
| Chordstream | 15|3|26|47|1|35 | Fast sequence containing chords |
| Scratch mix | S1|4|6|S3|5 | Scratch combined with keyboard activity |
| CN mix | hold(3), 1|5|2|7 | Notes during sustained occupancy |

Families overlap. A chordstream may contain two stairs and an axis; do not force an exclusive label. Thresholds (minimum length, gap, cardinality) are experimental choices, not official terminology.

## Transformations
Mirror k→8−k; shift k→k+d if it remains within 1–7; fixed permutation of the seven keys; directional reversal; extension; fragmentation; reduction; layer addition; chordification; accent changes and substitution. Distinguish rhythmic, geometric and effort equivalence.

RANDOM (fixed-permutation model) has 7!=5040 possibilities. It preserves timing, chord size, lane equality and scratch; it can destroy stairs and change hand distribution. Do not generalize to modes that use different randomization rules.

## Reference detectors
Four consecutive event windows with gaps ≤24 pulses at 96 PPQ for stairs/trills; a stair requires a constant ±1 step, a trill requires A/B/A/B and the absence of the opposite key at the corresponding events. Periodic axis: ≥4 onsets spaced 48 or 96 pulses apart, with additional notes in at least half the gaps and at least two distinct secondary lanes. See [findings](../research/empirical-findings.md).
