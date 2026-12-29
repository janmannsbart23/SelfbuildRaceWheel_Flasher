# CLAUDE.md – SelfbuildRaceWheel_Flasher

@CODING-GUIDELINES.md

`CODING-GUIDELINES.md` is a copy of the general rules. Do not change it here.

## This repository

Published web flasher for the RaceWheel steering wheels. See `README.md`.

- The content is generated from the release repository (`general/pc/webflasher/tools/make_release.py`). Change the source
  there, not here.
- `firmware/` must stay byte-identical to the checksums in `firmware/manifest.json`.
- `vendor/` is third-party code.
- This repository is public: no internal keys, no personal data.
