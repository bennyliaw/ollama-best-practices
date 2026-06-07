# Ollama Integration Patterns

Ollama exposes two compatible APIs:
- **OpenAI-compatible:** `http://localhost:11434/v1` — works with OpenAI SDK, LangChain, LlamaIndex, CrewAI, AutoGen, Cline, Cursor
- **Anthropic-compatible:** `http://localhost:11434` — works with Anthropic SDK via `ANTHROPIC_BASE_URL`

---

## Python (OpenAI SDK)

One pattern covers all major frameworks — just swap `base_url` and `model`:

```python
from openai import OpenAI

client = OpenAI(
    base_url="http://localhost:11434/v1",
    api_key="ollama",  # value is ignored by Ollama, but required by the SDK
)

MODELS = {
    "coding":    "qwen3.5:35b-a3b",     # ★ MoE — 3B active, 42 tps, 262K ctx (best for agentic)
    "chat":      "gemma4:26b",
    "reasoning": "deepseek-r1:32b",
    "fast":      "qwen3:8b",
}
```

### LangChain

```python
from langchain_openai import ChatOpenAI
llm = ChatOpenAI(base_url="http://localhost:11434/v1", api_key="ollama", model=MODELS["coding"])
```

### CrewAI

```python
from crewai import LLM
llm = LLM(model="ollama/qwen3.5:35b-a3b", base_url="http://localhost:11434")
```

### Local ↔ cloud toggle

```bash
# .env
USE_LOCAL=true
LOCAL_BASE_URL=http://localhost:11434/v1
ANTHROPIC_API_KEY=sk-ant-...
```

```python
import os
if os.getenv("USE_LOCAL") == "true":
    client = OpenAI(base_url=os.getenv("LOCAL_BASE_URL"), api_key="ollama")
else:
    import anthropic
    client = anthropic.Anthropic()
```

---

## Stripping DeepSeek R1 think tokens

R1 outputs `<think>...</think>` blocks before its answer. Useful for manual inspection; must be stripped in pipelines:

```python
import re

def strip_thinking(text: str) -> str:
    return re.sub(r'<think>.*?</think>', '', text, flags=re.DOTALL).strip()
```

---

## Smoke test

Run after setup to verify all models are responding before experimenting:

```python
from openai import OpenAI

client = OpenAI(base_url="http://localhost:11434/v1", api_key="ollama")

for model in ["qwen3.5:35b-a3b", "gemma4:26b", "deepseek-r1:32b", "qwen3:8b"]:
    try:
        r = client.chat.completions.create(
            model=model,
            messages=[{"role": "user", "content": "reply with OK only"}],
            max_tokens=5,
        )
        print(f"OK  {model}: {r.choices[0].message.content.strip()}")
    except Exception as e:
        print(f"ERR {model}: {e}")
```

---

## mlx-lm (bleeding-edge models)

For models not yet in Ollama's registry. Same OpenAI-compatible API, different port:

```bash
uv tool install mlx-lm

mlx_lm.server \
  --model mlx-community/Qwen3.5-35B-A3B-4bit \
  --port 8080
```

Use `base_url="http://localhost:8080/v1"` — everything else is identical. Install with `uv tool`, never `pip install --break-system-packages`.

---

## NanoClaw v2 (Anthropic SDK via ANTHROPIC_BASE_URL)

Route a NanoClaw agent group to Ollama instead of the Anthropic API.

Ollama speaks the Anthropic `/v1/messages` endpoint natively. Set these in the agent group's `container.json`:

```json
{
  "env": {
    "ANTHROPIC_BASE_URL": "http://host.docker.internal:11434",
    "NO_PROXY": "host.docker.internal",
    "no_proxy": "host.docker.internal"
  },
  "blockedHosts": ["api.anthropic.com"]
}
```

`host.docker.internal` resolves to the Mac host from inside Docker. `blockedHosts` adds `--add-host api.anthropic.com:0.0.0.0` so even a misconfigured model name can't accidentally bill the real API.

Set the model in `data/v2-sessions/<agent-group-id>/.claude-shared/settings.json`:

```json
{ "model": "gemma4:26b" }
```

Use the exact name from `ollama list`. To revert: remove `env`, `blockedHosts`, and `model` — no rebuild needed.

See `nanoclaw-v2/docs/ollama.md` for the full NanoClaw walkthrough and the `/add-ollama-provider` skill.

---

## IDE integration

### Cline (VS Code)

**Standard setup** — Ollama auto-sizes context (~32K on 32GB Air):
```
Provider:  OpenAI Compatible
Base URL:  http://localhost:11434/v1
API Key:   ollama
Model:     qwen3.5:35b-a3b
```

**For 64K context (tuned model):** The tuned model `qwen3.5:35b-a3b-64k` has `num_ctx 65536` baked in so Cline picks it up automatically. Use this if you frequently hit the context limit in long agentic sessions:

```
Provider:  OpenAI Compatible
Base URL:  http://localhost:11434/v1
API Key:   ollama
Model:     qwen3.5:35b-a3b-64k
```

The Cline status bar shows the active context length. If the model fails to load (412 error), lower `num_ctx` in the [Modelfile](Modelfile.qwen3.5-35b-a3b-64k) and recreate. See [Context window](README.md#context-window) for details.

### Cursor
Settings → Models → Add Model → OpenAI Compatible:
```
Base URL:  http://localhost:11434/v1
API Key:   ollama
Model:     qwen3.5:35b-a3b
```

### Open WebUI (chat GUI)
```bash
docker run -d -p 3000:80 \
  -v open-webui:/app/backend/data \
  --add-host=host.docker.internal:host-gateway \
  ghcr.io/open-webui/open-webui:main
```

Visit `localhost:3000`. Zero model duplication — talks directly to Ollama's API. Supports RAG, conversation history, system prompts, multimodel chat.

---

## Tools skipped and why

| Tool | Reason |
|------|--------|
| LM Studio | Duplicates model storage — Ollama already manages this |
| Jan AI | Superseded by Open WebUI |
| vLLM | Linux/NVIDIA only |
| Continue.dev | Cline is better for agentic use |
| llama.cpp raw | Ollama wraps it with a cleaner API |
