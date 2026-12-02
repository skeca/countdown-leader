# AGENTS.md — countdown-leader

Public repo (MIT). Python generator for countdown leaders with a 2-pop: ProRes 422 HQ, BT.709, 48 kHz / 24-bit stereo. Keep every file here public-safe: no personal paths, no private notes.

## Layout

| Path | What |
|---|---|
| `generate.py` | Renders one leader and encodes it with ffmpeg |
| `media_spec.py` | The editorial matrix (styles × rates × rasters) shared by build and QA |
| `verify_media.py`, `verify_swatches.py` | Independent ffprobe/decode checks of the output |
| `package_release.py`, `package.sh` | Builds and validates the release zip |
| `docs/spec.md` | What the leaders contain and why |
| `tests/` | `make test`; offline except for needing ffmpeg 6+ on PATH |

## Work

- Setup: `python3 -m venv .venv && .venv/bin/pip install -r requirements.txt` (a venv elsewhere works: `make PY=/path/to/python`). Needs ffmpeg 6+.
- `make test` before committing. `make -j6` builds all 90 files; builds are slow and heavy, so put them off the repo: `make OUT=/path/out`.
- Docs: README, CHANGELOG (what shipped), ROADMAP (what is open; open work is tracked as GitHub issues). No worklog files.
- Commits: imperative subject. No AI-attribution trailers (`.git/hooks/commit-msg` rejects them).
- Never publish history other than `main`; do not push `--all` or `--mirror`.
- Do not change the pop position, levels or rate tags without updating `docs/spec.md`, CHANGELOG and the tests.
