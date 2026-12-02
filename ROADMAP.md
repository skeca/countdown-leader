# Roadmap

Open work is tracked as [GitHub issues](https://github.com/skeca/countdown-leader/issues); this file records direction and known limits.

## Known limits

- **Strict decoded limits.** If a receiver imposes strict decoded signal limits, a separate delivery profile is needed, with every decoded frame measured against those tolerances. Not built.
- **23.976 pop position** (48 frames, 2.002 s real time) follows convention; no primary spec was found.

## Next

| Area | Item |
|---|---|
| Delivery | Strict-limit delivery profile (above) |
| Provenance | Record spec editions and retrieval dates for each cited reference (EBU Tech 3203, R68, Apple TN2227, Deluxe DCP spec) |
| Reproducibility | Record ffmpeg/ffprobe versions beside QA evidence; move the audit scripts into `tools/audit/` |
| Packaging | Lockfile; ruff in CI; split `generate.py` into a package (`render`, `audio`, `encode`, `cli`) and scripts into `scripts/` |
| CI | Faster runs (cache media or split fast tests from the full build, now 8–13 min) |
| Build | `make package` rebuilds all 90 movies whenever the Makefile is newer than the outputs (e.g. after an off-repo move or a Makefile edit); decide whether to drop `Makefile` from the movie prerequisites or package without rebuilding |
| Citation | Zenodo DOI for v1.0.0, then add it to `CITATION.cff` and the README |
