# AGENTS — Qwen4-35B-A3B-Dflash2-INT8

This repository holds the text and configuration files of the Hugging Face model repository `Lumnus/Qwen4-35B-A3B-Dflash2-INT8`, a DFlash2 draft model for speculative decoding: `README.md` (the model card), `config.json`, `LICENSE` and `MANIFEST.sha256`. The weight file `model.safetensors` is not in git. It lives on Hugging Face, and `MANIFEST.sha256` lists every file of the release with its sha256, the weights included.

## What an edit here does

README and config edits made here are what the Hugging Face upload publishes: the upload takes every non-weight file from a clean checkout of `main`. Edit, commit to `main`, push; nothing else carries the text.

1. `README.md` is the model card, front matter included. It is public text. Every number in it comes from a measurement of this checkpoint on the engine the row names; if a row was not measured, the card says so.
2. `config.json` is the source model's config plus a `quantization_config` block; the card quotes its sha256. Change it only with the weights.
3. `MANIFEST.sha256` holds one `sha256  name` line per release file except `README.md`. When a non-weight file changes, regenerate its line with `sha256sum`.
4. `LICENSE` is RadixArk's Apache License 2.0 file from the source repository, unchanged.

## Conventions

1. No internal hostnames, paths, tracker labels or session references in any file here: everything is public.
2. The target model's checkpoint: `Lumnus/Qwen4-35B-A3B-W4A8-AutoRound`. The engine and run kit: https://github.com/Lumnus/b70-flash-next/tree/v0.35.0-b70.8 (release `v0.35.0-b70.8`).
3. Direct to `main`, no private branches. This repository is canonical on Forgejo and mirrored to GitHub; push to Forgejo only.
