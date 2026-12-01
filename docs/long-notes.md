# CN, HCN, BSS and MSS

Charge Note (CN), Hell Charge Note (HCN), Back Spin Scratch (BSS) and Multi-Spin Scratch (MSS) require distinct note types and execution semantics. Verify specific rules by game version and format; do not reduce all types to an extended tap.

Proposed representation: control, onset, ending, type, required onset/ending actions and occupancy. A release is not counted as a new ordinary onset in NPS. A source's note count may include scored endpoints.

## Design
Consider sustained notes before adding layers; the occupied resource limits possible fingerings. Evaluate entries, notes during occupancy and releases. In particular, combining scratch with CN requires checking technique, side and simultaneity.

## Data
TexTage contains c1/c2 and hcn, but their complete semantics (flags, fragments across measures, endpoints and special types) remain partially audited. Do not infer that a matching note count validates durations. Reconstruct intervals, review measure boundaries and compare examples against an independent viewer. Distinguish data anomalies from real antipatterns.
