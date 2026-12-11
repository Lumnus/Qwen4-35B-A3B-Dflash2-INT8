---
base_model: RadixArk/Qwen4-35B-A3B-Dflash2
base_model_relation: quantized
license: apache-2.0
pipeline_tag: text-generation
tags:
- speculative-decoding
- dflash2
- draft-model
- compressed-tensors
- w8a8
- int8
- qwen4
- vllm
- intel-xpu
- intel-arc
---

# Qwen4-35B-A3B-Dflash2-INT8

INT8 (W8A8) DFlash2 draft model for [Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) and its quantizations, in compressed-tensors format. It is a data-free round-to-nearest quantization of RadixArk's [Qwen4-35B-A3B-Dflash2](https://huggingface.co/RadixArk/Qwen4-35B-A3B-Dflash2); the architecture and the BF16 codebooks are unchanged. It is a draft model only: the target verifies every token.

The INT8 drafter gives small, acceptable improvements over the BF16 one: 34 % smaller file, more KV cache room, acceptance level and code decode slightly higher (table below).

## Who it is for

Recommended for Intel Arc Pro B70 users with the kit [github.com/Lumnus/b70-flash-next](https://github.com/Lumnus/b70-flash-next/tree/v0.35.0-b70.8) (release `v0.35.0-b70.8`, which carries the presets), together with [Lumnus/Qwen4-35B-A3B-W4A8-AutoRound](https://huggingface.co/Lumnus/Qwen4-35B-A3B-W4A8-AutoRound). Useful on other INT8-capable GPUs (Intel, AMD, NVIDIA Ampere and newer) with any engine that supports DFlash2 and captures the target's hidden states the SGLang way (kept in `config.json`).

## Quick start

The `q4m*-l35d8d-8` presets on the kit's `v0.35.0-b70.8` branch use it. Generic path, 7 draft tokens, draft tensor parallel equal to the target's:

```bash
vllm serve <target> --speculative-config '{"method":"dflash","model":"Lumnus/Qwen4-35B-A3B-Dflash2-INT8","num_speculative_tokens":7,"draft_tensor_parallel_size":<cards>}'
```

## Results

2 x Arc Pro B70, kit engine `l35`, target [Lumnus/Qwen4-35B-A3B-W4A8-AutoRound](https://huggingface.co/Lumnus/Qwen4-35B-A3B-W4A8-AutoRound), thinking off, single runs.

| | BF16 source drafter | this INT8 drafter |
|---|---|---|
| KV cache, tokens | 2,508,107 | 2,533,834 (+1.0 %) |
| code: tokens per step / decode | 5.55 / 360.1 tok/s | 5.58 / 373.7 tok/s (+3.8 %) |
| prose: tokens per step / decode | 2.14 / 135.1 tok/s | 2.05 / 133.4 tok/s (-1.3 %) |

## License and attribution

Apache License 2.0; `LICENSE` is RadixArk's, unchanged. Only the 46 linear layers were quantized (round-to-nearest, no training) and a `quantization_config` was added to `config.json`. The model is the work of RadixArk, built on the DFlash method; the target is by the Qwen team. Lumnus is not affiliated with RadixArk, Qwen, Intel or the vLLM project.

Tag `v1`.
