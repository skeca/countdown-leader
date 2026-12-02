# Countdown leaders with a 2-pop

[![tests](https://github.com/skeca/countdown-leader/actions/workflows/test.yml/badge.svg)](https://github.com/skeca/countdown-leader/actions/workflows/test.yml) [![release](https://img.shields.io/github/v/release/skeca/countdown-leader)](https://github.com/skeca/countdown-leader/releases/latest) [![license](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

![Countdown leader, 24 fps](docs/figures/countdown.gif)

Countdown leaders for the start and end of an edit, with a one-frame 2-pop to check sync. The files are ProRes 422 HQ with BT.709 color and 48 kHz / 24-bit stereo audio. They come in HD, UHD and DCI sizes at 23.976, 24 and 25 fps.

## Download

Each link in the table below downloads one file from the latest release. The [releases page](https://github.com/skeca/countdown-leader/releases/latest) also has a zip containing all 90, and checksums.

There are three styles:

- **smpte** starts with PICTURE START, counts down from 8 to 3 with a sweep, then shows “2” for one frame with the pop.
- **simple** is black except for the single “2” frame and its pop.
- **tail** goes at the end of the edit, with the pop 2 seconds after the last frame.

Filenames follow the pattern `{style}_{raster}_{rate}.mov`, for example `smpte_uhd-scope_2397.mov`. The rate tags are `2397`, `24` and `25`.

<!-- downloads:start -->
| Raster | Size | Picture | smpte | simple | tail |
|---|---|---|---|---|---|
| `hd` | 1920×1080 | full frame | [23.976](https://github.com/skeca/countdown-leader/releases/latest/download/smpte_hd_2397.mov) · [24](https://github.com/skeca/countdown-leader/releases/latest/download/smpte_hd_24.mov) · [25](https://github.com/skeca/countdown-leader/releases/latest/download/smpte_hd_25.mov) | [23.976](https://github.com/skeca/countdown-leader/releases/latest/download/simple_hd_2397.mov) · [24](https://github.com/skeca/countdown-leader/releases/latest/download/simple_hd_24.mov) · [25](https://github.com/skeca/countdown-leader/releases/latest/download/simple_hd_25.mov) | [23.976](https://github.com/skeca/countdown-leader/releases/latest/download/tail_hd_2397.mov) · [24](https://github.com/skeca/countdown-leader/releases/latest/download/tail_hd_24.mov) · [25](https://github.com/skeca/countdown-leader/releases/latest/download/tail_hd_25.mov) |
| `hd-scope` | 1920×1080 | 2.39 in 1920×804 | [23.976](https://github.com/skeca/countdown-leader/releases/latest/download/smpte_hd-scope_2397.mov) · [24](https://github.com/skeca/countdown-leader/releases/latest/download/smpte_hd-scope_24.mov) · [25](https://github.com/skeca/countdown-leader/releases/latest/download/smpte_hd-scope_25.mov) | [23.976](https://github.com/skeca/countdown-leader/releases/latest/download/simple_hd-scope_2397.mov) · [24](https://github.com/skeca/countdown-leader/releases/latest/download/simple_hd-scope_24.mov) · [25](https://github.com/skeca/countdown-leader/releases/latest/download/simple_hd-scope_25.mov) | [23.976](https://github.com/skeca/countdown-leader/releases/latest/download/tail_hd-scope_2397.mov) · [24](https://github.com/skeca/countdown-leader/releases/latest/download/tail_hd-scope_24.mov) · [25](https://github.com/skeca/countdown-leader/releases/latest/download/tail_hd-scope_25.mov) |
| `uhd` | 3840×2160 | full frame | [23.976](https://github.com/skeca/countdown-leader/releases/latest/download/smpte_uhd_2397.mov) · [24](https://github.com/skeca/countdown-leader/releases/latest/download/smpte_uhd_24.mov) · [25](https://github.com/skeca/countdown-leader/releases/latest/download/smpte_uhd_25.mov) | [23.976](https://github.com/skeca/countdown-leader/releases/latest/download/simple_uhd_2397.mov) · [24](https://github.com/skeca/countdown-leader/releases/latest/download/simple_uhd_24.mov) · [25](https://github.com/skeca/countdown-leader/releases/latest/download/simple_uhd_25.mov) | [23.976](https://github.com/skeca/countdown-leader/releases/latest/download/tail_uhd_2397.mov) · [24](https://github.com/skeca/countdown-leader/releases/latest/download/tail_uhd_24.mov) · [25](https://github.com/skeca/countdown-leader/releases/latest/download/tail_uhd_25.mov) |
| `uhd-scope` | 3840×2160 | 2.39 in 3840×1608 | [23.976](https://github.com/skeca/countdown-leader/releases/latest/download/smpte_uhd-scope_2397.mov) · [24](https://github.com/skeca/countdown-leader/releases/latest/download/smpte_uhd-scope_24.mov) · [25](https://github.com/skeca/countdown-leader/releases/latest/download/smpte_uhd-scope_25.mov) | [23.976](https://github.com/skeca/countdown-leader/releases/latest/download/simple_uhd-scope_2397.mov) · [24](https://github.com/skeca/countdown-leader/releases/latest/download/simple_uhd-scope_24.mov) · [25](https://github.com/skeca/countdown-leader/releases/latest/download/simple_uhd-scope_25.mov) | [23.976](https://github.com/skeca/countdown-leader/releases/latest/download/tail_uhd-scope_2397.mov) · [24](https://github.com/skeca/countdown-leader/releases/latest/download/tail_uhd-scope_24.mov) · [25](https://github.com/skeca/countdown-leader/releases/latest/download/tail_uhd-scope_25.mov) |
| `2k-full` | 2048×1080 | DCI full container | [23.976](https://github.com/skeca/countdown-leader/releases/latest/download/smpte_2k-full_2397.mov) · [24](https://github.com/skeca/countdown-leader/releases/latest/download/smpte_2k-full_24.mov) · [25](https://github.com/skeca/countdown-leader/releases/latest/download/smpte_2k-full_25.mov) | [23.976](https://github.com/skeca/countdown-leader/releases/latest/download/simple_2k-full_2397.mov) · [24](https://github.com/skeca/countdown-leader/releases/latest/download/simple_2k-full_24.mov) · [25](https://github.com/skeca/countdown-leader/releases/latest/download/simple_2k-full_25.mov) | [23.976](https://github.com/skeca/countdown-leader/releases/latest/download/tail_2k-full_2397.mov) · [24](https://github.com/skeca/countdown-leader/releases/latest/download/tail_2k-full_24.mov) · [25](https://github.com/skeca/countdown-leader/releases/latest/download/tail_2k-full_25.mov) |
| `2k-flat` | 1998×1080 | DCI Flat, 1.85 | [23.976](https://github.com/skeca/countdown-leader/releases/latest/download/smpte_2k-flat_2397.mov) · [24](https://github.com/skeca/countdown-leader/releases/latest/download/smpte_2k-flat_24.mov) · [25](https://github.com/skeca/countdown-leader/releases/latest/download/smpte_2k-flat_25.mov) | [23.976](https://github.com/skeca/countdown-leader/releases/latest/download/simple_2k-flat_2397.mov) · [24](https://github.com/skeca/countdown-leader/releases/latest/download/simple_2k-flat_24.mov) · [25](https://github.com/skeca/countdown-leader/releases/latest/download/simple_2k-flat_25.mov) | [23.976](https://github.com/skeca/countdown-leader/releases/latest/download/tail_2k-flat_2397.mov) · [24](https://github.com/skeca/countdown-leader/releases/latest/download/tail_2k-flat_24.mov) · [25](https://github.com/skeca/countdown-leader/releases/latest/download/tail_2k-flat_25.mov) |
| `2k-scope` | 2048×858 | DCI Scope, 2.39 | [23.976](https://github.com/skeca/countdown-leader/releases/latest/download/smpte_2k-scope_2397.mov) · [24](https://github.com/skeca/countdown-leader/releases/latest/download/smpte_2k-scope_24.mov) · [25](https://github.com/skeca/countdown-leader/releases/latest/download/smpte_2k-scope_25.mov) | [23.976](https://github.com/skeca/countdown-leader/releases/latest/download/simple_2k-scope_2397.mov) · [24](https://github.com/skeca/countdown-leader/releases/latest/download/simple_2k-scope_24.mov) · [25](https://github.com/skeca/countdown-leader/releases/latest/download/simple_2k-scope_25.mov) | [23.976](https://github.com/skeca/countdown-leader/releases/latest/download/tail_2k-scope_2397.mov) · [24](https://github.com/skeca/countdown-leader/releases/latest/download/tail_2k-scope_24.mov) · [25](https://github.com/skeca/countdown-leader/releases/latest/download/tail_2k-scope_25.mov) |
| `4k-full` | 4096×2160 | DCI full container | [23.976](https://github.com/skeca/countdown-leader/releases/latest/download/smpte_4k-full_2397.mov) · [24](https://github.com/skeca/countdown-leader/releases/latest/download/smpte_4k-full_24.mov) · [25](https://github.com/skeca/countdown-leader/releases/latest/download/smpte_4k-full_25.mov) | [23.976](https://github.com/skeca/countdown-leader/releases/latest/download/simple_4k-full_2397.mov) · [24](https://github.com/skeca/countdown-leader/releases/latest/download/simple_4k-full_24.mov) · [25](https://github.com/skeca/countdown-leader/releases/latest/download/simple_4k-full_25.mov) | [23.976](https://github.com/skeca/countdown-leader/releases/latest/download/tail_4k-full_2397.mov) · [24](https://github.com/skeca/countdown-leader/releases/latest/download/tail_4k-full_24.mov) · [25](https://github.com/skeca/countdown-leader/releases/latest/download/tail_4k-full_25.mov) |
| `4k-flat` | 3996×2160 | DCI Flat, 1.85 | [23.976](https://github.com/skeca/countdown-leader/releases/latest/download/smpte_4k-flat_2397.mov) · [24](https://github.com/skeca/countdown-leader/releases/latest/download/smpte_4k-flat_24.mov) · [25](https://github.com/skeca/countdown-leader/releases/latest/download/smpte_4k-flat_25.mov) | [23.976](https://github.com/skeca/countdown-leader/releases/latest/download/simple_4k-flat_2397.mov) · [24](https://github.com/skeca/countdown-leader/releases/latest/download/simple_4k-flat_24.mov) · [25](https://github.com/skeca/countdown-leader/releases/latest/download/simple_4k-flat_25.mov) | [23.976](https://github.com/skeca/countdown-leader/releases/latest/download/tail_4k-flat_2397.mov) · [24](https://github.com/skeca/countdown-leader/releases/latest/download/tail_4k-flat_24.mov) · [25](https://github.com/skeca/countdown-leader/releases/latest/download/tail_4k-flat_25.mov) |
| `4k-scope` | 4096×1716 | DCI Scope, 2.39 | [23.976](https://github.com/skeca/countdown-leader/releases/latest/download/smpte_4k-scope_2397.mov) · [24](https://github.com/skeca/countdown-leader/releases/latest/download/smpte_4k-scope_24.mov) · [25](https://github.com/skeca/countdown-leader/releases/latest/download/smpte_4k-scope_25.mov) | [23.976](https://github.com/skeca/countdown-leader/releases/latest/download/simple_4k-scope_2397.mov) · [24](https://github.com/skeca/countdown-leader/releases/latest/download/simple_4k-scope_24.mov) · [25](https://github.com/skeca/countdown-leader/releases/latest/download/simple_4k-scope_25.mov) | [23.976](https://github.com/skeca/countdown-leader/releases/latest/download/tail_4k-scope_2397.mov) · [24](https://github.com/skeca/countdown-leader/releases/latest/download/tail_4k-scope_24.mov) · [25](https://github.com/skeca/countdown-leader/releases/latest/download/tail_4k-scope_25.mov) |
<!-- downloads:end -->

The smpte files are 30–90 MB each, and simple and tail are 6–20 MB. The zip of all 90 is 1.2 GB.

## How to use them

Choose a file that matches your timeline's frame rate. Place the head leader directly before the first frame of picture and the tail leader directly after the last frame. The head leader already includes the 2 seconds between the pop and picture, so you don't need to add any black or leave a gap.

![Head leader, program, tail leader](docs/figures/timeline.svg)

The pop is a one-frame, 1 kHz tone at −20 dBFS on both channels. It falls 48 frames before picture at 24 and 23.976 fps, or 50 frames before picture at 25 fps. At 23.976 fps, those 48 frames take 2.002 seconds. You can generate a version at −18 dBFS with `--pop-dbfs -18`.

## How to build your own

You need Python 3.11+ and FFmpeg 6+ (with `prores_ks`).

```sh
python3 -m venv .venv && .venv/bin/pip install -r requirements.txt
.venv/bin/python generate.py --style smpte --fps 24 --width 3840 --height 2160 \
  --active-aspect 2.39 --out my-leader.mov
```

To build all 90 files, run `make -j6`. Run `make test` to check the code.

To build a release zip, run `./package.sh 1.0.0`. The script also checks the files in the finished archive. [docs/spec.md](docs/spec.md) describes how the leaders are generated and what the checks cover.

## Scope and rights

These are editorial leaders, not a claim of conformance to SMPTE ST 55 or RP 428-6 (cinema leader). Layout follows the structure of EBU Tech 3203 with original artwork; no SMPTE or EBU artwork is reproduced. Only the fonts are third-party (below). Open work and known limits are in [ROADMAP.md](ROADMAP.md).

## License

The code and documentation are licensed under [MIT](LICENSE). The Big Shoulders Display and Inter fonts are licensed separately under [SIL OFL 1.1](fonts/OFL.txt). You can use the leaders however you like, with no credit required.
