# BetterMuslim models

Files that the BetterMuslim app downloads once, when someone first opens a feature that needs them. The app checks each file's size and md5 before it uses it.

## Memorise: `ggml-whisper-base-ar-quran-q5_1.bin`

This is the speech model for the Memorise tab, and it runs on the phone. No audio leaves the device.

- Download: [release `memorise-v1`](https://github.com/AhmedKhaledAK/bettermuslim-models/releases/tag/memorise-v1)
- Source: [tarteel-ai/whisper-base-ar-quran](https://huggingface.co/tarteel-ai/whisper-base-ar-quran), revision `fa07a8388b0a3969473357a48146320dd8cfbd36`
- Licence: Apache License 2.0 (see [LICENSE](LICENSE)). Copyright the original authors (Tarteel AI).
- Changes made:
  - converted to the whisper.cpp (ggml) format with whisper.cpp's `models/convert-h5-to-ggml.py` (commit `c331e9ca`), with `max_length` set to 448 in `config.json`;
  - then quantised to q5_1 with `whisper-quantize` (whisper.cpp 1.9.6).

  The weights are otherwise unchanged.
- Size: 59707625 bytes
- md5: `088cd9dda521234ea2671a2d5d8ed048`

A new model gets a new file name and a new release. Files in a release are never replaced.
