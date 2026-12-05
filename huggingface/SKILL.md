---
name: huggingface
description: "HuggingFace Hub for local model work: discovering and downloading models (especially GGUFs) for llama.cpp/Ollama, choosing quantizations, and handling gated repos. Use when fetching a model from huggingface.co for local inference, picking a GGUF quant, or wiring a downloaded model into llama.cpp or Ollama."
---

# HuggingFace (local GGUF / llama.cpp workflow)

The HuggingFace Hub is where the models you run locally come from. This skill covers getting a model off the hub and onto your machine as a GGUF that llama.cpp or Ollama can serve. Once the weights are on disk, the `inference-optimisation` skill takes over for serving and tuning.

## Downloading
- CLI: `hf download <repo_id> --include "*.gguf" --local-dir ./models/<name>` (login first with `hf auth login`).
- Python: `from huggingface_hub import snapshot_download; snapshot_download(repo_id, allow_patterns=["*.gguf"], local_dir="./models/<name>")`.
- Gated models (Llama, Mistral, and many others) require `HF_TOKEN` **and** accepting the license on the model's page first, or the download returns 401.

## Choosing a GGUF quantization
GGUF files are quantized; the suffix encodes precision vs. memory:
- `F16` / `Q8_0` — near-lossless, largest; use when memory has room.
- `Q6_K` — strong quality/size balance for larger models.
- `Q5_K_M` / `Q4_K_M` — the sweet spot for most local runs; `Q4_K_M` is the default pick.
- `Q3_*` / `Q2_*` — smallest, for tight memory; expect noticeable quality loss.
- `_K` (K-quants) are mixed-precision and beat flat quants of the same bit width.

Pick the highest quant that still fits your memory budget with headroom for the KV cache at your target context.

## Running it
- llama.cpp: `llama-server -m ./models/<name>/<file>.gguf -ngl 99 -c 8192` (or `llama-cli` for a one-shot). For tok/s, context, and speculative-decoding tuning, use the `inference-optimisation` skill.
- Ollama: `ollama pull <model>`, or import a specific GGUF via a `Modelfile` (`FROM ./models/<name>/<file>.gguf`).

## Discovery
- Community repos repack popular models into every quant — search the hub for `<model> GGUF` and look for `lmstudio-community`, `bartowski`, and `QuantFactory`.
- Read the model card for context length, license, and recommended settings before you download.
