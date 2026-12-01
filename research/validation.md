# Validation protocol

1. Integrity: pin the input hash and parser commit; audit deduplication, counts, timestamps, positions, CN, tempo, stops and irregular measures. Compare a stratified sample with a viewer or independent authorized source. Record exclusions.
2. Detectors: positive/negative synthetic examples, measure boundaries, chords, overlap and sensitivity to windows and thresholds. Human labeling and inter-annotator agreement.
3. References: permute key masks within each chart, conditioning on chord size and phase; preserve timing and scratch where applicable. Also compare with models that preserve autocorrelation and motifs. Use multiple seeds and resample by song, not by overlapping window.
4. Motor models: compare techniques and costs, report alternatives and errors against video annotations. Calibrate parameters with volunteer participants; distinguish proxies from physiological measurements.
5. Difficulty: split training/test sets by song; control BPM, duration, version, category, gauge and options. Compare against NPS as a baseline; evaluate ranking, error and calibration by level.
6. Experimental reconstruction: hide lanes of test charts and reconstruct alternatives while preserving timing, cardinality and motifs. Compare pattern distributions, transitions, effort and blind review. Do not require an exact copy of the original.
7. Publication: each experiment requires a question, data version, method, denominators, controls, uncertainty, limitations, reproducible code and results. Do not mark it as replicated until it has been run and verified.

Completion criteria: parser cross-checked for positions/durations; detectors evaluated; rules with evidence and exceptions; flow and difficulty models calibrated; human validation documented. Quantitative acceptance thresholds must be set before each experiment.
