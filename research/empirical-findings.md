# Historical empirical findings register

These results are transcribed from previous research reports; they were not rerun when creating the repository. They are not official statistics and do not demonstrate causality. Samples and definitions vary between studies. Reproduction requires recovering the scripts and authorized data, pinning hashes and resolving parser differences.

## E07 — Corpus, chords and local patterns

8,846 unique SP charts after deduplication; 8,653 accepted by the reference parser, 7,770 with a level. Rejected: 182 errors and 11 count discrepancies. The following figures refer to the analyzed subset.

| Levels | Same-color two-key chords | Adjacent two-key chords | Key 1 in two-key chords |
|---|---:|---:|---:|
| 1–4 | 79.54% | 1.26% | 53.26% |
| 5–6 | 76.59% | 0.96% | 55.79% |
| 7–9 | 68.28% | 2.12% | 54.26% |
| 10–12 | 60.87% | 6.19% | 42.96% |

1,098,621 two-key chords in total; uniform combinatorial reference: same color 9/21=42.86%, adjacent 6/21=28.57%, key 1 6/21=28.57%. The uniform reference ignores marginal frequencies, accents and other constraints. At levels 10–12, 703,015 two-key chords; pairs 1+7, 1+5 and 1+3 account for 8.95%, 8.86% and 8.53%.

In 1,424,539 windows of three keyboard events with gaps ≤24 pulses (96 PPQ), the proportion of mixed windows containing chords increases to 76.72% at level 12, compared with 0.91% at level 2. Alternation between zones 1–3 and 4–7 in consecutive fast single-key pairs reaches 66.59% at level 5 and 53.48% at level 12. Fixed zones are not equivalent to actual hands.

## E08 — Phrases, anchors and scaling

Greedy segmentation of fast blocks (gap ≤24 pulses, minimum 3 events): 1,997,727 events; chord coverage rises from 3.43% (1–4) to 31.37% (10–12); trill coverage falls from 14.35% to 3.08%. Exclusive segmentation introduces biases; do not compare directly with multilabel detectors.

| Pairs | n | Median timing retention | Median lane+timing retention | Temporal expansion (median) |
|---|---:|---:|---:|---:|
| B→N | 775 | 96.89% | 40.32% | 50.81% |
| N→H | 2459 | 98.87% | 48.81% | 35.27% |
| H→A | 2453 | 99.51% | 57.67% | 17.52% |
| A→L | 254 | 99.63% | 74.44% | 9.79% |

5,941 pairs, same song path and compatible measure lengths and tc map. Temporal expansion expresses the fraction of timestamps in the higher difficulty that are new. Verify exact denominators and scratch handling in the script before using this as a benchmark. Lane retention at shared timestamps exceeds a fixed-permutation reference. These results do not imply that one difficulty is produced by copying another.

In 5,182 aligned charts, frequency of key 1 on quarter-note beats vs off-beat (10–12): 26.98% vs 10.41%. Scratch simultaneity with the keyboard: 37.62% (1–4) and 79.15% (10–12). These are geometric associations, not identification of instruments or fingerings.

## E09 — Motifs, embedded stairs, scratch and CN

Comparison of 262,346 eligible pairs of adjacent standard measures; minimum four events and three distinct lanes. With identical relative-timing and chord-size signatures, the proportion of pairs admitting a fixed transformation (exact, mirror, shift or permutation) is:

| Levels | Adjacent pairs with identical signature | Fixed transformation | Distant control ≥8 measures |
|---|---:|---:|---:|
| 1–4 | 3633 | 56.87% | 44.73% |
| 5–6 | 9875 | 46.08% | 26.09% |
| 7–9 | 11790 | 37.13% | 21.43% |
| 10–12 | 11203 | 26.03% | 15.10% |

Stairs: monotonic adjacent-lane trajectories of at least four events with gaps ≤24 pulses. At 10–12, fast-event coverage by pure stairs is 3.59%, by stairs embedded in chords 15.33%, and by their union 18.89%. In exact four-event windows, 67,850 embedded stairs versus 12,348.63 expected under independent selection conditioned on chord size and on/off-beat phase (5.49×). Windows overlap and the references do not preserve all dependencies.

CN: 1,983 charts with keyboard CN fragments; strictly interior onsets with exactly one held lane and one free key, 36,201 cases at 10–12, 29.76% in the same fixed zone. Flag semantics and fragment joining remain pending. Do not infer which fingers were actually used.

Scratch: at levels 10–12, key 1 in the single-key event immediately following an off-beat two-key chord, gap ≤24: 5.3% with scratch at the central event (n=4,219) vs 9.5% without scratch (n=95,241). Not matched by song, BPM and exact chord.

## E10 — Multilabel chordstreams and periodic axes

Four consecutive keyboard-event windows with gaps ≤24; chordstream = block ≥8 events, ≥50% chords. Strict trill A/B/A/B with absence of the opposite key; compatible trajectories do not share the same onset. Reference: shuffle masks within chart/size/metrical phase (96,48,24,other), one seed.

At levels 10–12: 169,235 windows within chordstreams of 1,536 charts. Windows with two compatible trajectories: 2,858 observed vs 283 shuffled (10.10×; 1.69% of windows). Stairs 24,484 vs 6,196; trills 38,723 vs 14,180; two stairs 1,966 vs 56; stair+trill 1,070 vs 92. This is neither instrumental separation nor proof of execution technique.

Axes: periodic onsets every 48 or 96 pulses, ≥4, secondary activity in at least half the gaps and two distinct secondary lanes.

| Level | Observed axes | Shuffled reference | Observed mean length | Residual with stair or trill |
|---|---:|---:|---:|---:|
| 1–4 | 620 | 341 | 9.00 | 0 |
| 5–6 | 5186 | 2563 | 8.98 | 30 |
| 7–9 | 23441 | 13244 | 8.88 | 1219 |
| 10–12 | 80089 | 39495 | 7.49 | 20743 |

At 10–12, 25.90% of axes have a residual stair or trill vs 12.54% in the reference. Axes and windows may overlap; they are not independent samples.

## E11 — Global separation

Full report and artifacts not incorporated. Record as partial research; do not attribute numerical results without recovering the sources.

## E12 — Axis persistence and pacing

4,609 SP charts with levels and standard measures for axis continuity. Per-measure definition: quarter-note/eighth-note period; ≥75% of expected onsets, ≥75% of the lane's onsets periodic, secondary activity between ≥2 onsets. Compare the same period and phase with a reference based on the chart's lane distributions.

| Level | Adjacent pairs | Observed continuity | Reference | Reappearance after one measure without an axis | Reference |
|---|---:|---:|---:|---:|---:|
| 1–4 | 830 | 66.75% | 54.28% | 49.78% | 43.32% |
| 5–6 | 5106 | 73.68% | 60.84% | 65.37% | 53.77% |
| 7–9 | 20702 | 79.61% | 63.71% | 66.88% | 58.99% |
| 10–12 | 51165 | 73.15% | 53.25% | 52.15% | 46.63% |

For adjacent 10–12 pairs, difference +19.90 pp; historical 95% CI +19.19 to +20.60 pp using 1,000 song-clustered resamples. For reappearance, n=225/1103/3421/6905 respectively. Absence of detection does not imply silence.

Pacing: 7,161 constant-BPM SP charts with levels, 2 s windows and 0.5 s step, playable interval between first onset and last onset/release. Onsets include CN starts and scratch, not releases.

| Level | n | Mean NPS (median) | Local P95 | Peak | Peak/mean |
|---|---:|---:|---:|---:|---:|
| 1–4 | 1006 | 3.09 | 4.50 | 5.50 | 1.75 |
| 5–6 | 1552 | 4.75 | 6.82 | 8.00 | 1.64 |
| 7–9 | 2090 | 7.38 | 10.00 | 12.00 | 1.58 |
| 10–12 | 2513 | 11.36 | 15.82 | 18.50 | 1.59 |

Fraction of maxima in the final fifth (ties apportioned):

| Level | 1 s | 2 s | 4 s |
|---|---:|---:|---:|
| 1–4 | 29.91% | 31.26% | 31.45% |
| 5–6 | 33.23% | 35.46% | 37.36% |
| 7–9 | 35.68% | 38.86% | 40.27% |
| 10–12 | 42.27% | 46.08% | 48.70% |

4,798 pairs with equal BPM and duration difference ≤5 s: median Pearson correlation of relative profiles B→N 0.506 (258), N→H 0.740 (2141), H→A 0.835 (2159), A→L 0.859 (240). A matched different-song baseline is missing. The analysis does not measure fatigue or biomechanical difficulty; do not generalize to variable BPM.

## Next step
Recover the original scripts, JSON results and documentation for each study, verify redistribution terms, remove references outside the scope and reproduce the results. Add hashes, versions, seeds and verifiable execution results. Do not replace historical results if they differ: record both and explain the change.
