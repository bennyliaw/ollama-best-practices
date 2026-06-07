# Ollama Best Practices

Personal reference for running Ollama on MacBook Air M5 32GB. Distilled from benchmarking sessions and production use in NanoClaw v2.

**Hardware:** MacBook Air M5 32GB unified memory  
**Ollama version:** 0.30.4 (brew, `/opt/homebrew/bin/ollama`)

---

## Contents

- [Setup](#setup)
- [Important env vars](#important-env-vars)
- [Model selection](#model-selection)
- [Benchmarking correctly](#benchmarking-correctly)
- [Known quirks](#known-quirks)
- [Context window](#context-window)
- [Integration patterns](integration.md)
- [Full benchmark table](benchmarks.md)

---

## Setup

```bash
brew install ollama
```

The brew formula only ships the MLX runner. The `llama-server` runtime was manually extracted from `ollama-darwin.tgz` into:
```
/opt/homebrew/Cellar/ollama/0.30.4/libexec/lib/ollama/
```
This is needed for non-MLX model variants.

gemma4 models require ollama 0.30.4+. Older versions return a 412 error.

### Run mode: foreground server (experimentation / benchmarking)

```bash
ollama serve
```

Use this for benchmarking, testing new models, or iterating on env var tuning. You can pass env vars inline without touching config files:

```bash
OLLAMA_MAX_LOADED_MODELS=1 OLLAMA_KEEP_ALIVE=5m ollama serve
```

Kill with `Ctrl+C` or `killall ollama`. No cleanup needed — the service plist is never touched.

### Run mode: background service (permanent / prod)

```bash
brew services start ollama   # start on login, run in background
brew services stop ollama    # stop the service
```

Use this when you want ollama always available — for example if you have IDE integrations, agentic frameworks, or Open WebUI pointing at it. Env vars must be set in `~/.zshrc` or via the launchd plist (see below).

### Important env vars

Set in `~/.zshrc` for the brew service, or pass at serve time:

```bash
export OLLAMA_KEEP_ALIVE="5m"        # unload idle models after 5 min
export OLLAMA_MAX_LOADED_MODELS=1    # keep only 1 model in memory at a time
export OLLAMA_NUM_PARALLEL=1         # no parallel requests
```

When running manually (e.g. for benchmarking):

```bash
OLLAMA_MAX_LOADED_MODELS=1 OLLAMA_KEEP_ALIVE=5m ollama serve
```

**Why this matters on a fanless 32GB machine:** A single large model (e.g. deepseek-r1:32b) reports 28GB in `ollama ps` even though it downloads at 19GB. Without `MAX_LOADED_MODELS=1`, two models can silently co-reside and thrash the unified memory pool, making every inference look slow. On a MacBook Air (passive cooling), swap + sustained load also accelerates thermal throttling, compounding the slowdown.

---

## Model selection

Use **MLX variants** on M-series Macs — they run natively via Apple's MLX framework. `-mlx` is smaller/faster; `-mlx-bf16` is full precision and higher quality when RAM allows.

**Do not use `gemma4:12b`** (plain tag) — it doesn't exist in the registry. Only MLX variants exist at 12b size.

| Model | Type | Size | tps | Max ctx | Auto-sized | Best for |
|-------|------|------|-----|---------|------------|----------|
| `qwen3.5:35b-a3b` | MoE | 23 GB | 42 | 262K | ~32K | ★ Agentic coding primary — fast, reliable tool use |
| `qwen3.5:9b-mlx` | Dense MLX | 8.9 GB | ~20 | 262K | ~128K+ | ★ Agentic coding fallback — excellent speed/context for size |
| `qwen3.5:27b-mlx` | Dense MLX | 19 GB | ~7 | 262K | ~32K | Agentic capable, dense quality — slower but usable in Cline |
| `qwen3:8b` | Dense | 5.2 GB | 24 | 128K | ~64–128K | Lightweight agentic fallback, multilingual |
| `gemma4:26b` | MoE MLX | 17 GB | 42 | 256K | ~8K (observed) | General reasoning, agentic capable — MoE 4B active, native function calling. Context auto-sizes low; bump num_ctx manually. |
| `gemma4:12b-mlx` | Dense MLX | 10 GB | 14 | 256K | ~8K (observed) | Chat, vision, agentic capable — native function calling. Context auto-sizes low; bump num_ctx manually. |
| `gemma4:12b-mlx-bf16` | Dense MLX | 23 GB | 5 | 256K | ~8K (observed) | Higher quality chat — same 256K ceiling, auto-sizes low |
| `qwen2.5-coder:32b` | Dense | 19 GB | — | 32K | 32K (max) | **Unusable** — >1 min on simple prompt, temps rose, never returned |
| `deepseek-r1:32b` | Dense | 19 GB | 6 | 128K | ~4–8K | **Avoid for agentic** — reasoning model, tool use unreliable, >10 min responses |

For agentic workloads (file read/write, shell tool use), prefer `qwen3.5:35b-a3b`. For a fallback, `qwen3.5:9b-mlx` is excellent — 20 tps, 262K context, agentic capable, only 8.9 GB.

### Why the MoE wins for agentic coding

1. **MoE efficiency** — Only 3B of its 35B params are active per token, similar to `gemma4:26b` (4B active of 26B). Both hit 42 tps for this reason. The Qwen MoE wins on context: 262K vs 256K, and better tool use reliability in practice.
2. **RAM headroom** — At 23 GB, it leaves ~9 GB for system + KV cache. A 64K context window (~2–3 GB KV cache) is feasible. On a dense 32B model, a 64K window would exhaust RAM entirely.
3. **Tool use reliability** — It handles function calling and multi-turn agentic loops well. `deepseek-r1:32b` cannot reliably use tools due to its `<think>` token structure.
4. **262K max context** — Architecturally supports the longest context of any model that fits. You can push to 128K+ if you accept swap.

To create a tuned 64K variant of the agentic coding model, see [Context window → Override at the model level](#context-window).

See [benchmarks.md](benchmarks.md) for the full timing table.

---

## Benchmarking correctly

Getting contaminated results is easy. Follow this checklist every time:

1. **Run `ollama ps` first** — verify it's empty before starting. If anything is loaded, kill it.
2. **Bounce ollama between each model test:**
   ```bash
   killall ollama
   OLLAMA_MAX_LOADED_MODELS=1 OLLAMA_KEEP_ALIVE=5m ollama serve
   ```
3. **Run one model at a time in the foreground** — results are visible immediately, no background noise.
4. **Watch for rising latencies across runs** — e.g. 7s → 35s → 126s. On a Pro the root cause is almost always swap/memory pressure. On the fanless Air it could be swap *or* thermal throttling (or both). In either case: discard those results and re-run after bouncing.
5. **Average 3 warm runs** for each condition (cold, warm-simple, warm-medium).

**Why:** deepseek-r1:32b was silently holding 28GB in memory during a benchmark session, causing all other model tests to swap catastrophically. `gemma4:12b-mlx` appeared to take 25s+ when it actually runs at 8.6s clean. `ollama ps` would have caught it immediately.

---

## Known quirks

- `deepseek-r1:32b` reports 28GB in `ollama ps` despite a 19GB download size.
- `gemma4:12b` (plain tag) does not exist in the registry — only `-mlx` and `-mlx-bf16` variants.
- MLX variants (`-mlx`, `-mlx-bf16`) only work on M-series Macs — don't try them on Intel.
- `OLLAMA_MAX_LOADED_MODELS=1` must be passed at serve time — it is not read from `~/.zshrc` when ollama is running as a brew service. Set it in the launchd plist or pass it manually when serving.

---

## Context window

Ollama attempts to **auto-size `num_ctx` based on available RAM** when loading a model, rather than always forcing a single default. On this 32GB MacBook Air, `qwen3.5:35b-a3b` lands at **32K** in practice — visible in the status line of the consuming app (e.g. Cline/Claude). Smaller models like `qwen3:8b` may get a larger window since there's more headroom.

**Auto-sized ≠ max context.** `gemma4` models were observed auto-sizing to ~8K on this machine, but their architectural ceiling is 256K. Always check the Auto-sized column in the [model selection table](#model-selection) and bump `num_ctx` manually if your task needs more.

To see what a loaded model actually got:
```bash
ollama ps
```

### Override at the client / API level (works with any start method)

Pass `num_ctx` per-request in the API — works whether ollama was started via `brew services`, `ollama serve`, or Docker:

```python
from openai import OpenAI

client = OpenAI(base_url="http://localhost:11434/v1", api_key="ollama")
r = client.chat.completions.create(
    model="qwen3.5:35b-a3b",
    messages=[{"role": "user", "content": "..."}],
    extra_body={"num_ctx": 65536},   # override for this request only
)
```

In **Cline/Claude**, set it in the provider configuration (VS Code → Cline → API Provider → OpenAI Compatible → Model settings):

```
Provider:   OpenAI Compatible
Base URL:   http://localhost:11434/v1
API Key:    ollama
Model ID:   qwen3.5:35b-a3b
Context Length (maxTokens): 32000   # <-- this maps to num_ctx
```

The Cline status bar will update to show the configured context length. Reduce the number if you hit the `412` error (not enough RAM).

### Override at the model level (creates a renamed tag)

Use this when you want a permanent tuned model that auto-loads with the right window everywhere:

```bash
ollama show qwen3.5:35b-a3b --modelfile > Modelfile
# edit: PARAMETER num_ctx 65536   # 64K
# or:   PARAMETER num_ctx 131072  # 128K
ollama create qwen3.5:35b-a3b-64k -f Modelfile
```

Then use `qwen3.5:35b-a3b-64k` as the model name. No per-request options needed — the window is baked in.

This repo includes the actual Modelfile used to create the tuned model on this machine at [`Modelfile.qwen3.5-35b-a3b-64k`](Modelfile.qwen3.5-35b-a3b-64k).

**RAM cost:** Context window memory scales roughly as `num_ctx × hidden_size × 2 bytes` for key-value cache. A 128K window on a ~26B model costs ~8–10 GB of RAM on top of the model weights. On a 32GB Air, this quickly exhausts available memory and triggers swap.

**When a model doesn't support the requested context size:**
Ollama silently truncates the input to whatever the model's maximum supported context is. There is no error — the model just "forgets" the earliest part of the conversation or prompt. See the Max ctx and Auto-sized columns in the [model selection table](#model-selection) for per-model limits.

If you set `num_ctx` above the model's max, Ollama silently caps it. The only way to confirm is by checking the model's architecture (e.g. RoPE base frequency limits) or observing truncation in responses.

When loading a model with more context than RAM allows, Ollama returns a **`failed to load model: 412`** error (context too large to fit). This is the same error code gemma4 models returned on ollama < 0.30.4 — but in this case it means "not enough free RAM for that context window size." Lower `num_ctx` and retry.
