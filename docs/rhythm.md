# Rhythmic grammar

At constant BPM, a quarter note lasts 60000/BPM ms. A subdivision n per 4/4 measure lasts 240000/(BPM·n) ms. At 130 BPM, a sixteenth note lasts ~115.38 ms; at 174 BPM, ~86.21 ms. A thirty-second note at 87 BPM is temporally equivalent to a sixteenth note at 174 BPM.

Preserve subdivisions, accents, syncopation, swing, polyrhythm and deliberate offsets (zure). Do not automatically quantize to sixteenth notes; a position outside that grid may be a legitimate musical subdivision (e.g., a triplet).

Retain rational metrical coordinates and a tempo map; integer PPQ is a storage choice and may not represent every fraction. Convert to seconds by integrating each tempo segment and stops, if present. Do not use minimum or maximum BPM as a substitute for initial BPM.

Visually reconstructed data may omit small offsets; distinguish source precision from expressive deviations. Results for constant BPM do not generalize to charts with SOF-LAN without validation.

Examples and theory: [IIDX.org](https://iidx.org/theory/basic_music_theory), [TexTage](https://textage.cc/libscore/index.html).
