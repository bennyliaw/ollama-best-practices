# Ollama Model Benchmarks

Hardware: MacBook Air M5 32GB unified memory  
Ollama: 0.30.4 with MLX runner  
Benchmarked: June 2026

All times are averages of 3 clean runs with `ollama ps` verified empty before each model test. See [benchmarking correctly](README.md#benchmarking-correctly) for methodology.

## Timing table

| Model | Size | Cold¹ | Warm simple² | Warm medium³ | tps | Thinking |
|-------|------|-------|-------------|--------------|-----|----------|
| `gemma4:12b-mlx` | 10 GB | 3.9s | 3.7s | 4.9s | 14 | Visible inline |
| `gemma4:26b` | 17 GB | 7.6s | 3.0s | 2.8s | 42 | *Visible inline |
| `gemma4:12b-mlx-bf16` | 23 GB | 30.2s | 8.6s | 16.2s | 5 | Visible inline |
| `qwen3:8b` | 5.2 GB | 5.9s | 5.5s | 7.6s | 24 | *Visible inline |
| `qwen3.5:9b-mlx` | 8.9 GB | n/a | n/a | n/a | ~20 | Not tested |
| `qwen3.5:27b-mlx` | 19 GB | n/a | n/a | n/a | ~7 | Not tested |
| `qwen3.5:35b-a3b` | 23 GB | 11.6s | 6.0s | 26.2s | 42 | *Visible inline |
| `qwen2.5-coder:32b` | 19 GB | n/a | >60s⁵ | n/a | — | Not tested |
| `deepseek-r1:32b` | 19 GB | 196.8s | >600s⁴ | n/a | 6 | *Visible inline |

¹ Cold: model not pre-loaded, simple prompt ("Reply with just ok").  
² Warm simple: model already in memory, single-token prompt ("Reply with just ok"), avg 3 runs.  
³ Warm medium: model in memory, short code prompt ("Write a Python hello world program"), avg 3 runs.  
⁴ deepseek-r1 generates extensive reasoning tokens before responding — timed out after 600s on a trivial warm prompt.  
⁵ qwen2.5-coder:32b did not return on a simple "hi" after >1 min. Temps rose visibly, ollama logs showed slow progress. Aborted — dense 32B is too heavy for the fanless Air.

## Notes

- `gemma4:26b` warm medium (2.8s) is faster than warm simple (3.0s) — likely measurement noise at these speeds.
- `gemma4:26b` surprisingly faster than `gemma4:12b-mlx` on medium tasks despite 7GB more RAM.
- `gemma4:12b-mlx-bf16` showed 25s+ times in early tests — that was contamination from deepseek sitting in memory. Clean baseline is 8.6s.
- `deepseek-r1:32b` cold time (196.8s) is real — it takes ~3 minutes just to load the model. The warm timeout (>600s) is not a load issue; it's the reasoning token generation.

## Knowledge cutoffs

- `gemma4:12b-mlx`, `gemma4:26b`: Jan 2025 (model self-reports "early 2024" but HuggingFace card + bf16 variant confirm Jan 2025)
- `qwen3:8b`, `qwen3.5:35b-a3b`: Oct 2024
- `deepseek-r1:32b`: Jul 2024

## Models to benchmark next

- `gemma4:31b` — ~30GB, tight on 32GB; leave as deliberate experiment, not daily driver. Watch Activity Monitor for swap pressure.
- DeepSeek V4 distilled 32B variants (when available)
- Llama 5 (when released — Llama 4 underdelivered)
