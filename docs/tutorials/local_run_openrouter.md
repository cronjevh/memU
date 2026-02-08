# Running memU Locally with OpenRouter

This guide is for running the memU memory framework and examples **locally** using your **OpenRouter** API key (no downloaded executables). Good for trying the “AI personal assistant” style flows on a separate machine with cost control (e.g. OpenRouter auto-topup disabled).

---

## Prerequisites

- **Python 3.13+** (see [.python-version](.python-version))
- **OpenRouter API key** from [openrouter.ai/keys](https://openrouter.ai/keys)
- (Optional) **uv** for install: `pip install uv` or [install uv](https://docs.astral.sh/uv/getting-started/installation/)

---

## 1. Install the project

From the repo root (`c:\git\memU`):

**Option A – with uv (recommended)**

```powershell
make install
```

This creates a venv, syncs dependencies, and installs pre-commit.

**Option B – with pip**

```powershell
pip install -e .
```

For the **proactive chat example** (Claude + memU) you also need the optional dependency:

```powershell
pip install -e ".[claude]"
```

---

## 2. Set your API key

**PowerShell:**

```powershell
$env:OPENROUTER_API_KEY = "your_openrouter_api_key_here"
```

**Cmd:**

```cmd
set OPENROUTER_API_KEY=your_openrouter_api_key_here
```

Keep this in the same terminal session where you run the examples, or set it in your user environment.

---

## 3. Verify OpenRouter (memory only, no bot)

Use in-memory storage (no database) to confirm memU + OpenRouter work:

```powershell
cd c:\git\memU
uv run python tests/test_openrouter.py
```

Or run the OpenRouter example that processes conversation files and writes category markdown:

```powershell
uv run python examples/example_4_openrouter_memory.py
```

If these complete without errors, your local OpenRouter setup is working.

---

## 4. Run the “proactive” assistant (memory + chat)

The **proactive demo** (`examples/proactive/proactive.py`) is a chat loop that:

- Uses **Claude** (Anthropic) for the conversational agent (via `claude-agent-sdk`).
- Uses **memU** for memory (memorize conversation, todos, etc.).

By default the proactive memory layer expects `OPENAI_API_KEY`. This repo can use **OpenRouter for memory** when `OPENROUTER_API_KEY` is set (see `examples/proactive/memory/local/common.py`). So you can:

- Use **OpenRouter for memU (memory)** – set `OPENROUTER_API_KEY` (and optionally leave `OPENAI_API_KEY` unset if you only use OpenRouter for memory).
- Use **Claude for the chat agent** – set `ANTHROPIC_API_KEY` so the proactive chat can talk to Claude.

**Steps:**

1. Install with Claude extra:
   ```powershell
   pip install -e ".[claude]"
   ```
2. Set keys (at least one for memory, and one for the agent if you run the proactive script):
   ```powershell
   $env:OPENROUTER_API_KEY = "your_openrouter_key"
   $env:ANTHROPIC_API_KEY  = "your_anthropic_key"   # for proactive chat
   ```
3. Run the proactive example from repo root:
   ```powershell
   uv run python examples/proactive/proactive.py
   ```
   Or:
   ```powershell
   cd examples/proactive
   python proactive.py
   ```
   Type in the terminal; use `quit` or `exit` to end. Memory will be written under `examples/proactive/memory/local/data/` (conversation JSONs) and memU will use the configured backend (OpenRouter when `OPENROUTER_API_KEY` is set).

---

## 5. Optional: persistent storage (PostgreSQL)

For persistent memory across runs (not in-memory):

1. Start PostgreSQL with pgvector:
   ```powershell
   docker run -d --name memu-postgres `
     -e POSTGRES_USER=postgres `
     -e POSTGRES_PASSWORD=postgres `
     -e POSTGRES_DB=memu `
     -p 5432:5432 `
     pgvector/pgvector:pg16
   ```
2. Install postgres extra and run the postgres test:
   ```powershell
   pip install -e ".[postgres]"
   $env:OPENROUTER_API_KEY = "your_key"
   uv run python tests/test_postgres.py
   ```
   For your own scripts, pass a `database_config` that uses this Postgres instance (see README and tests).

---

## Summary

| Goal                         | Command / step |
|-----------------------------|----------------|
| Install                     | `make install` or `pip install -e .` |
| Set key                     | `$env:OPENROUTER_API_KEY = "..."` |
| Quick OpenRouter check      | `uv run python tests/test_openrouter.py` |
| Conversation → memory only  | `uv run python examples/example_4_openrouter_memory.py` |
| Proactive chat (Claude+memU)| `pip install -e ".[claude]"`, set keys, `uv run python examples/proactive/proactive.py` |
| Persistent DB               | Docker Postgres + `.[postgres]` + `database_config` in code |

Using OpenRouter with auto-topup disabled is a good way to cap cost while you experiment locally.
