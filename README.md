# AI Code Reviewer — Local starter

Runs a local language model through Ollama. No OpenAI API key or paid cloud API is required.

## Requirements
- Windows 11
- Python 3.10+
- Ollama for Windows

## 1. Install Ollama and download a model

Install: https://ollama.com/download/windows

In PowerShell:

```powershell
ollama --version
ollama pull qwen3.5:4b
ollama run qwen3.5:4b
```

Try a prompt, then type `/bye`. The model is several GB. Without a dedicated GPU,
it uses CPU/system RAM and responses may be slower.

## 2. Set up Python

Extract the ZIP and open `ai-code-reviewer` in VS Code. In its terminal:

```powershell
cd ai-engine
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

If activation is blocked:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\.venv\Scripts\Activate.ps1
```

Install dependencies:

```powershell
python -m pip install -r requirements.txt
```

## 3. Configure

Copy `.env.example` to `.env`:

```powershell
Copy-Item .env.example .env
```

The default model is `qwen3.5:4b`. Check the exact installed name with `ollama list`
and update `OLLAMA_MODEL` in `.env` if necessary. No API key is needed.
Do not commit `.env` to GitHub.

## 4. Review a source file

Make sure the Ollama desktop app is running. From `ai-engine`:

```powershell
python main.py path\to\your-code.js
```

The script sends the file to Ollama's local HTTP API and prints the review.
Start with a small source file.

## Troubleshooting

**`ollama` not recognized:** reopen PowerShell after installing Ollama.

**Cannot connect:** start Ollama and test:

```powershell
Invoke-RestMethod http://localhost:11434/api/tags
```

**Model not found:** check `ollama list`, then run `ollama pull qwen3.5:4b`.

**Slow response:** CPU-only inference is slower. Keep inputs small and close
memory-heavy applications.

## What this teaches

- Calling a locally hosted LLM over HTTP
- Sending prompts and source code
- Receiving generated output
- Handling connection, timeout and HTTP errors

AI reviews can be wrong or incomplete. Treat findings as suggestions, not proof
that code is secure. Next milestones: structured JSON, static analysis, tests,
GitHub integration and a web dashboard.
