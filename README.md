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

# Qwen4-35B-A3B-Dflash2-INT8: DFlash2 draft model for Qwen4-35B-A3B, W8A8 (INT8)

> [!Important]
> This is a draft model for speculative decoding. It is not a language model on its own: it proposes tokens, and the target model verifies every one. Produced for and tested with the kit [github.com/Lumnus/b70-flash-next](https://github.com/Lumnus/b70-flash-next) (`main`), on Intel Arc Pro B70 cards. It is a generic compressed-tensors INT8 (W8A8) checkpoint: any INT8-capable engine with DFlash2 support can run it, or be adapted to run it.

This is the DFlash2 draft model that RadixArk published for Qwen4-35B-A3B ([RadixArk/Qwen4-35B-A3B-Dflash2](https://huggingface.co/RadixArk/Qwen4-35B-A3B-Dflash2), revision `cb9d9b21`), with its linear layers quantized to INT8 weights and INT8 activations. We did not train it and did not change its architecture or its non-linear tensors.

## What it drafts for

Target: [Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) and its quantizations. We serve it with [Lumnus/Qwen4-35B-A3B-W4A8-AutoRound](https://huggingface.co/Lumnus/Qwen4-35B-A3B-W4A8-AutoRound) (our W4A8 AutoRound checkpoint). The draft reads hidden states from five target layers (19, 23, 27, 31, 35 of 40); it shares the target's embedding and output head and ships neither. Verification width is 8 tokens: an anchor and 7 proposals.

The source model was trained against SGLang's capture of those layers (the layer's next attention input after the hyper-connection mix). Our engine reads that convention from the checkpoint's `config.json` (`specforge_artifact.format: "sglang"`), which we kept unchanged; an engine that captures the plain mean of the hyper-connection streams will accept far less (see Measured results).

## What was changed

Data-free round-to-nearest quantization, no calibration data, a torch script with the same arithmetic and file layout as llm-compressor's compressed-tensors output (llm-compressor itself was not installed on our host):

1. 46 linear layers (the `fc` input projection, the q, k, v, o, gate, up and down projections of the 5 layers, and the 10 convolution kernel projections) are INT8 with one symmetric scale per output channel; activations are quantized to INT8 per token at run time.
2. 35 tensors stay BF16 and byte-identical to the source (checked after writing): the candidate selector's hidden projection and both codebooks, the norms, the convolution base kernels.
3. Weight error against the BF16 weights, relative L2: mean 0.951 %, range 0.834 % to 2.170 % over the 46 layers (`fc` highest at 2.170 %).
4. Size: `model.safetensors` 790,326,352 B to 523,148,344 B (-267,178,008 B, -33.8 %). The two codebooks (127,139,840 B each) stay BF16, so the draft's memory on the card drops by about 0.25 GiB at draft tensor parallel 1.
5. `config.json` is the source's plus a `quantization_config` block (it names itself compressed-tensors 0.20.1, copied from our Qwen3.8-27B INT8 draft; the file was not written by that library version).

`model.safetensors` sha256 `c531094f0fa7ae245bd5b4f06bce0c4eea54c5af640cfc5283916066f03defc8`; `config.json` sha256 `722146dc1e45cdbcdb216d177f38214c91fad90b235fe7017ba66c544e3a463a`.

## Engine

The measured rows were taken with the kit [github.com/Lumnus/b70-flash-next](https://github.com/Lumnus/b70-flash-next) (`main`) and its engine ([github.com/Lumnus/vllm](https://github.com/Lumnus/vllm), [github.com/Lumnus/vllm-xpu-kernels](https://github.com/Lumnus/vllm-xpu-kernels)) on Intel Arc Pro B70 cards. The checkpoint is a generic compressed-tensors INT8 (W8A8) checkpoint; any INT8-capable engine with DFlash2 support can run it, or be adapted to run it. The draft reads the target's hidden states by the SGLang convention described above, so an engine has to capture the same layers the same way. Upstream's SGLang recipe is on the source card.

Speculative config of our release definitions (7 draft tokens, draft tensor parallel equal to the card count, 2 on two cards, 1 on one):

```
--speculative-config '{"method":"dflash","model":"<this repo, local path>","num_speculative_tokens":7,"draft_tensor_parallel_size":<cards>,"draft_sample_method":"probabilistic","rejection_sample_method":"standard","attention_backend":"TRITON_ATTN"}'
--per-request-spec-decode-metrics summary
```

## Measured results

Target: our W4A8 AutoRound checkpoint (200 iterations), Intel Arc Pro B70, engine `l35` (vLLM `8b5c7c4e0f`), 7 draft tokens. "Set" rows are the engine's own counters over 4 prompts x 2 repetitions x 512 tokens: code at temperature 0, prose at 0.7.

| | 2 cards, BF16 source draft | 2 cards, this W8A8 draft | 1 card, BF16 source draft | 1 card, this W8A8 draft |
|---|---|---|---|---|
| KV cache, tokens | 2,508,107 | 2,533,834 (+25,727, +1.0 %) | 395,486 | 416,168 (+20,682, +5.2 %) |
| code: tokens per step | 5.550 | 5.580 (+0.030, +0.5 %) | 5.418 | 5.433 (+0.015, +0.3 %) |
| code: decode, tok/s | 360.1 | 373.7 (+13.6, +3.8 %) | 279.4 | 285.2 (+5.8, +2.1 %) |
| prose: tokens per step | 2.140 | 2.051 (-0.089, -4.2 %) | 2.142 | 2.154 (+0.012, +0.6 %) |
| prose: decode, tok/s | 135.1 | 133.4 (-1.7, -1.3 %) | 110.2 | 111.2 (+1.0, +0.9 %) |

Acceptance follows the text: code accepts about 4.6 of the 7 drafted tokens per step on average, free prose about 1.1 (tokens per step minus the one the target always adds; derived from the rows above).

Against the engine's built-in INT8 multi-token-prediction head on two cards (same checkpoint and tree): code 373.7 vs 201.8 tok/s with this draft (+171.9, +85.2 %), prose 133.4 vs 131.4 (+2.0, +1.5 %); the BF16-draft rows of the same comparison are +78.4 % and +2.8 % (the W8A8 comparison is derived from the rows above).

Effect of the capture convention (earlier checkpoint, W4A8 round-to-nearest, same drafter in BF16): before the engine read the SGLang convention, mean tokens per step were 1.9 to 2.6 across the quality traffic; after it, code 4.73 and prose 1.89.

Not measured, stated plainly:

1. Decode speed with this drafter against no drafter in the same set shape: the no-drafter rows are single-prompt decode runs (105.8 / 104.7 tok/s on two cards, 92.4 on one card), not code and prose sets.

2. 32K prefill and 2K x 16 rows exist for the W8A8 definitions and for the one-card BF16 draft, not for the two-card BF16 draft.
3. The upstream card's acceptance numbers (average 4.35 at temperature 1 over six tasks, GB300, SGLang, NVFP4 target, context 40,960) are theirs, on another target; ours are above.
4. Context beyond the tested prompts, and agentic workloads, with a draft.

## Limitations

1. Limited testing, as above; all rows are single runs. Two-card prose acceptance is 4.2 % lower than the BF16 draft's, within one run's spread but the one soft spot.
2. All rows were measured with the kit's engine on Intel Arc Pro B70 cards.
3. The source draft was evaluated up to a 40,960-token serving context; its configured maximum is 1,048,576 and acceptance at longer context is not established by the source or by us.
4. The codebooks and selector projection stay BF16.

## License and attribution

The source model is licensed Apache-2.0 by RadixArk (Copyright 2026 RadixArk). This repository is a derivative (quantized) work and keeps the source's own license: `LICENSE` is RadixArk's file from the source repository (revision `162f0a55`), unchanged, and no other license applies here.

Changes, as the license asks us to state them: we quantized the 46 linear layers of `model.safetensors` to INT8 and added a `quantization_config` block to `config.json`, as described under "What was changed". Nothing else differs from the source: the architecture, the config values and the 35 BF16 tensors are unchanged. We did not train the model. The source card carries no citation request and no NOTICE file.

The model is the work of RadixArk, built on the DFlash method and trained against the Qwen4-35B-A3B target; the target is the work of the Qwen team under its own license, see its card.

## Not affiliated

Lumnus is independent. We are not affiliated with or endorsed by RadixArk, the Qwen team, Intel or the vLLM project; their names here describe what this work builds from and runs on.
