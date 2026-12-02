# Changelog

## Unreleased — 2026-12-01

Repository tidy; no change to the leaders or the release.
- Added `AGENTS.md`, `ROADMAP.md`, `MEDIA.md`, `CLEARANCES.csv`, `CITATION.cff`, `CONTRIBUTING.md`, an issue template, Dependabot, and a README scope and rights note (editorial profile, not SMPTE-conformant; original artwork).
- `pyproject.toml` with dependency ranges and a ruff config; ruff runs in CI.
- `Makefile`: `OUT`, `DIST` and `PY` overridable; QA report goes to `$(OUT)/qa.json` instead of `/tmp`. Tests use the running interpreter.
- Generated `out/` and `dist/` moved off the repo tree (see `MEDIA.md`).

## 1.0.0 — 2026-11-13

First release. 90 leaders: the `smpte` and `simple` heads and a `tail`, at 23.976, 24 and 25 fps, in ten HD, UHD and DCI rasters.
