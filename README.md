# domi

`domi` is a lightweight local coding agent for code repositories. It runs directly in the terminal, inspects the current workspace, uses a constrained set of tools to read, modify files, run commands, and persists session state in a local `.domi/` directory.

Think of it as a command-line assistant that can work continuously inside a repo, rather than just a pure chat window. Use it for debugging, test fixing, codebase analysis, or executing one-off engineering tasks within your current project.

## What it's good for

- Diagnosing test failures in a local repository
- Reading the current code structure and suggesting changes
- Iterating incrementally on existing files rather than reasoning in the abstract
- Preserving context across a session and resuming previous work

## Key features

- Package name: `domi`
- CLI command: `domi`
- Module entry: `python -m domi`
- Sessions saved under `.domi/sessions/`
- Per-run artifacts saved under `.domi/runs/<run_id>/`
- Supports six model backends:
  - Ollama
  - OpenAI-compatible Responses API
  - Anthropic-compatible Messages API
  - DeepSeek Anthropic-compatible API
  - Groq
  - Gemini

## Screenshots

CLI help:

![domi help](assets/screenshots/domi-help.png)

Startup screen:

![domi start](assets/screenshots/domi-start.png)

REPL built-in commands and session path:

![domi repl](assets/screenshots/domi-repl.png)

## Installation

Requires Python 3.10+.

With `uv`:

```bash
uv sync
```

Or install in editable mode into your existing Python environment:

```bash
pip install -e .
```

## Quick start

Launch interactive mode in the current repository. DeepSeek is the recommended default:

```bash
uv run domi --provider deepseek
```

Point at a different working directory:

```bash
uv run domi --cwd /path/to/repo
```

Run a one-off task directly:

```bash
uv run domi --provider deepseek "inspect the test failures and propose a fix"
```

If the package is already installed in your environment:

```bash
python -m domi --provider deepseek
```

## Model backends

On startup, `domi` reads `.env` from the project root. Keep real keys in `.env`; the repo only ships `.env.example`. Configuration priority:

```text
explicit CLI flags > DOMI_* vars in .env > legacy env vars > code defaults
```

First-time setup:

```bash
cp .env.example .env
```

Then fill in the API key for whichever provider you want to use. `.env` is already in `.gitignore` — do not commit real keys.

### Ollama

```bash
ollama serve
ollama pull qwen3.5:4b
uv run domi --provider ollama --model qwen3.5:4b
```

### OpenAI-compatible

The default OpenAI-compatible endpoint is right.codes' Codex endpoint:

```bash
DOMI_OPENAI_API_BASE="https://www.right.codes/codex/v1"
DOMI_OPENAI_API_KEY="your-api-key"
DOMI_OPENAI_MODEL="gpt-5.4"
```

You can point it at any other OpenAI-compatible service:

```bash
DOMI_OPENAI_API_BASE="https://your-api.example/v1"
DOMI_OPENAI_API_KEY="your-api-key"
DOMI_OPENAI_MODEL="gpt-5.4"
```

```bash
uv run domi --provider openai
```

### Anthropic-compatible

The default Anthropic-compatible endpoint is right.codes' Claude endpoint:

```bash
DOMI_ANTHROPIC_API_BASE="https://www.right.codes/claude/v1"
DOMI_ANTHROPIC_API_KEY="your-api-key"
DOMI_ANTHROPIC_MODEL="claude-sonnet-4-6"
```

```bash
uv run domi --provider anthropic
```

If your backend reuses the same key across compatible endpoints, `domi` will fall back through `ANTHROPIC_API_KEY`, `DOMI_RIGHT_CODES_API_KEY`, `RIGHT_CODES_API_KEY`, `DOMI_OPENAI_API_KEY`, and `OPENAI_API_KEY` in that order.

### DeepSeek

```bash
DOMI_DEEPSEEK_API_KEY="your-api-key"
DOMI_DEEPSEEK_MODEL="deepseek-v4-pro"
```

```bash
uv run domi --provider deepseek
```

The default DeepSeek base URL is `https://api.deepseek.com/anthropic`, using DeepSeek's Anthropic-compatible interface. To route through a proxy, set `DOMI_DEEPSEEK_API_BASE` or pass `--base-url` at startup.

### Groq

```bash
DOMI_GROQ_API_KEY="your-api-key"
DOMI_GROQ_MODEL="llama-3.3-70b-versatile"
```

```bash
uv run domi --provider groq
```

The default Groq base URL is `https://api.groq.com/openai/v1`. To use a different model (e.g. `moonshard-3b`), set `DOMI_GROQ_MODEL` or pass `--model`.

### Gemini

```bash
DOMI_GEMINI_API_KEY="your-api-key"
DOMI_GEMINI_MODEL="gemini-2.0-flash"
```

```bash
uv run domi --provider gemini
```

The default Gemini base URL is `https://generativelanguage.googleapis.com/v1beta/openai`, using Google's OpenAI-compatible endpoint. To route through a proxy, set `DOMI_GEMINI_API_BASE` or pass `--base-url`.

## REPL commands

- `/help` — list built-in commands
- `/memory` — view distilled working memory
- `/session` — show the current session file path
- `/reset` — clear the current session state
- `/exit` or `/quit` — exit the REPL

## Safety and persistence

`domi` does not open all actions by default. High-risk operations such as shell execution and file writes are gated by an approval mode:

- `--approval ask`
- `--approval auto`
- `--approval never`

After each run, the following files are written to `.domi/runs/<run_id>/`:

- `task_state.json`
- `trace.jsonl`
- `report.json`

These are local-only by default and do not need to be committed alongside your repository.

## Development

If you have Ruff installed:

```bash
uv run ruff check .
```
