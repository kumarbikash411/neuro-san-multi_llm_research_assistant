# Project Summary

## Overview

The `neuro-san-multi_llm_research_assistant` repository is a minimal Neuro SAN example demonstrating a resilient multi-agent research assistant. It implements a compact multi-agent architecture that separates search summarization and synthesis, supports live web evidence gathering, and uses shared provider fallbacks for higher availability.

The project is designed as a lightweight example repository, suitable for deployment and adaptation, while keeping the core agent network and configuration minimal.

---

## What’s Included

- `config/developer_llm_config.hocon`
  - Shared LLM fallback configuration used by the worker agents.
- `registries/multi_llm_research_assistant.hocon`
  - The multi-agent network definition.
- `registries/manifest.hocon`
  - The active Neuro SAN manifest for serving the network.
- `registries/tools/ddgs_search.hocon`
  - Tool configuration for live DuckDuckGo web search.
- `registries/tools/manifest.hocon`
  - The tool manifest enabling the web search toolbox.
- `requirements.txt`
  - Python dependency list for this example.
- `ARCHITECTURE.md`
  - Detailed architecture description for the network.
- `README.md`
  - Setup, usage, and dependency documentation.
- `.gitignore`
  - Standard repository ignore rules.

---

## Architecture

The system is organized around a small, focused Neuro SAN agent network:

- `multi_llm_research_assistant`
  - The frontman/orchestrator.
  - Routes requests to task-specific workers.
- `search_worker`
  - Fast, low-cost summarization of evidence.
- `synthesis_worker`
  - High-quality analysis and composition.
- `web_search`
  - Live retrieval of web results using `ddgs_search`.

This architecture supports:

- task-aware routing
- separation of responsibilities
- cost and performance optimization
- evidence-based answers for current-topic queries

---

## How It Works

1. A user request enters `multi_llm_research_assistant`.
2. The frontman determines intent and routes the request:
   - `search_worker` for quick lookups and summarization
   - `synthesis_worker` for deeper composition and analysis
3. If current or external evidence is needed, `web_search` provides live results.
4. Both workers rely on a shared fallback chain from `config/developer_llm_config.hocon`.
5. The network returns a cohesive response, often including an explicit confidence note.

The frontman uses clear routing rules:

- Prefer `search_worker` for: `scan`, `gather`, `summarize`, `extract`
- Prefer `synthesis_worker` for: `synthesize`, `compare`, `write`, `recommend`

---

## Benefits

- **Resilience through fallback:** A shared provider fallback config allows the network to continue when a primary provider is unavailable.
- **Modularity:** Search and synthesis are separated into distinct agents.
- **Up-to-date results:** Live search improves relevance for current-event queries.
- **Minimal footprint:** Only essential files are included, making the example easy to understand and deploy.
- **Example-friendly:** Structured like a clean sample repo for learning and adaptation.

---

## Setup

1. Clone the repository:

```bash
git clone <repo-url>
cd neuro-san-multi_llm_research_assistant
```

2. Create and activate a Python virtual environment:

```bash
python -m venv .venv
source .venv/bin/activate        # macOS / Linux
# .venv\\Scripts\\activate     # Windows
```

3. Install dependencies:

```bash
pip install -r requirements.txt
```

4. Set your OpenAI API key:

```bash
echo "OPENAI_API_KEY=sk-..." > .env
```

Or export it directly:

```bash
export OPENAI_API_KEY=sk-...
```

---

## Run the Project

### Validate configuration

```bash
ns validate registries/multi_llm_research_assistant.hocon --registry-dir .
```

### Run the Neuro SAN network

```bash
ns run --manifest registries/manifest.hocon
```

---

## Project Structure

```
neuro-san-multi_llm_research_assistant/
├── config/
│   └── developer_llm_config.hocon
├── registries/
│   ├── manifest.hocon
│   ├── multi_llm_research_assistant.hocon
│   └── tools/
│       ├── ddgs_search.hocon
│       └── manifest.hocon
├── requirements.txt
├── ARCHITECTURE.md
├── LICENSE.txt
├── README.md
├── summary.md
└── .gitignore
```

Repository URL:

https://github.com/kumarbikash411/neuro-san-multi_llm_research_assistant

---

## Dependencies

Package | Version | Purpose
--- | --- | ---
leaf-common | >=1.2.44 | Common runtime utilities used by Neuro SAN components
neuro-san | 0.6.69 | Core multi-agent orchestration framework
nsflow | 0.6.16 | Neuro SAN runtime and workflow engine support
pyhocon | >=0.3.60 | HOCON configuration parsing for Neuro SAN manifests
python-dotenv | >=1.2.2,<2.0.0 | `.env` file support for environment variables
aiofiles | >=24.1.0 | Async file operations and I/O convenience
aiohttp | >=3.13.0,<4.0 | Async HTTP client support for external toolbox calls
beautifulsoup4 | >=4.12.0 | HTML parsing for web-based retrieval tools
langchain-mcp-adapters | >=0.1.7,<1.0 | MCP adapter integration for LangChain tools
langchain-openai | >=1.1.9,<2.0 | OpenAI provider integration for Neuro SAN LLMs
langchain-anthropic | >=1.4.3,<2.0 | Anthropic provider integration for fallback support
langchain-google-genai | >=4.2.2,<5.0 | Google Gemini provider integration for fallback support
ddgs | >=9.4.1 | DuckDuckGo search toolbox support
rich | >=14.2.0 | Rich text and logging formatting
pyvis | ~=0.3.2 | Network visualization support if visual exports are enabled
timedinput | >=0.1.1 | CLI timed input utilities used by Neuro SAN tooling
questionary | >=2.0.0 | Interactive CLI prompts

---

## Dependencies outside the repo

- `OPENAI_API_KEY` — required for OpenAI access and `gpt-5.2` in the fallback chain
- Optional fallback API keys:
  - `ANTHROPIC_API_KEY`
  - `GOOGLE_API_KEY`
- Internet access for `ddgs_search` and external provider API calls
- Python 3.13 environment
- Valid OpenAI billing/account access if using OpenAI models

---

## Troubleshooting

- **`OPENAI_API_KEY` not found** — ensure `.env` exists in the project root or the key is exported in your shell.
- **HOCON validation error** — run the validator and fix syntax issues in `registries/multi_llm_research_assistant.hocon`.
- **Port already in use** — switch to a different port if needed when starting Neuro SAN.
