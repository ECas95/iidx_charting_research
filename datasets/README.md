# Data

The historical corpus, stored outside Git, is a JSONL containing 25,509 records extracted from a viewer. Previous reports record 2,727 song paths and 16,663 path+difficulty combinations after deduplicating 1P/2P views: 8,846 SP and 7,817 DP.

Fields: url, title, artist, genre, bpm, difficulty, level, notes, lastMeasure, sp, dp, ln, tc, c1, c2, hcn. Initial analysis focuses on SP. Deduplicate views only after verifying data equality; do not identify different versions solely by title.

The historical decoder accepted 8,653 SP charts (7,770 with a level), with 182 errors and 11 count discrepancies. An exploratory audit of null values recovered 23 cases, which were not incorporated into subsequent statistics. Independent validation of positions and durations is required.

## Data policy
Original files, full charts, audio, keysounds, third-party images and PDFs are not included without authorization. Publish only original documentation, synthetic examples, aggregate statistics and code whose provenance/license has been reviewed. Keep authorized local datasets in datasets/raw/; record the SHA-256 hash, date, schema, filters, coverage and parser version. Source data is not automatically open merely because it is accessible on the web.
