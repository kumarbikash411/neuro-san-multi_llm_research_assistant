# Neuro SAN Multi-LLM Resilient Research Assistant

A minimal Neuro SAN multi-agent project that demonstrates:

- task-aware routing between specialized workers
- live web evidence retrieval via `ddgs_search`
- shared provider fallback configuration
- a compact example layout for deployment and validation

---

## Dependencies

This project relies on Python packages declared in `requirements.txt`.
The following table describes the main package dependencies used by this repo.

Package | Version | Purpose
--- | --- | ---
leaf-common | >=1.2.44 | Common runtime utilities used by Neuro SAN components
neuro-san | 0.6.69 | Core multi-agent orchestration framework
nsflow | 0.6.16 | Neuro SAN runtime and workflow engine support
pyhocon | >=0.3.60 | HOCON configuration parsing for Neuro SAN manifests
python-dotenv | >=1.2.2,<2.0.0 | `.env` file support for loading environment variables
aiofiles | >=24.1.0 | Asynchronous file operations and I/O convenience
aiohttp | >=3.13.0,<4.0 | Async HTTP client support for external toolbox calls
beautifulsoup4 | >=4.12.0 | HTML parsing for web-based retrieval tools
langchain-mcp-adapters | >=0.1.7,<1.0 | MCP adapter integration for LangChain tools
langchain-openai | >=1.1.9,<2.0 | OpenAI provider integration for Neuro SAN LLMs
langchain-anthropic | >=1.4.3,<2.0 | Anthropic provider integration for fallback support
langchain-google-genai | >=4.2.2,<5.0 | Google Gemini provider integration for fallback support
ddgs | >=9.4.1 | DuckDuckGo search toolbox
rich | >=14.2.0 | Rich text and logging formatting
pyvis | ~=0.3.2 | Network visualization support if visual exports are enabled
timedinput | >=0.1.1 | Command-line timed input utilities used by Neuro SAN tooling
questionary | >=2.0.0 | Interactive CLI prompts for optional setup flows

---

## Dependencies outside the main repo

These external requirements are not installed from `requirements.txt` and must be available separately:

- `OPENAI_API_KEY` — required for direct OpenAI access and for the `gpt-5.2` provider in the shared fallback chain.
- Optional provider credentials for fallback support:
  - `ANTHROPIC_API_KEY` — Anthropic provider support
  - `GOOGLE_API_KEY` — Google Gemini provider support
- Internet access — required for live `ddgs_search` web retrieval and any external LLM API calls.
- A valid OpenAI account and billing plan if using OpenAI models.
- A compatible Python 3.13 environment.

---

## Setup

### 1. Clone the repository

```bash
git clone <repo-url>
cd neuro-san-multi_llm_research_assistant
```

### 2. Create and activate a virtual environment

```bash
python -m venv .venv
source .venv/bin/activate        # macOS / Linux
# .venv\Scripts\activate       # Windows
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Set your OpenAI API key

Create a `.env` file in the project root:

```bash
echo "OPENAI_API_KEY=sk-..." > .env
```

Or export it directly in your shell:

```bash
export OPENAI_API_KEY=sk-...
```

---

## Running the App

### Validate the agent configuration (optional but recommended)

```bash
ns validate registries/multi_llm_research_assistant.hocon --registry-dir .
```

### Run the backend directly

```bash
ns run --manifest registries/manifest.hocon
```

This starts the Neuro SAN runtime with the minimal manifest and the `multi_llm_research_assistant` network.

---

## Project Structure

```
neuro-san-multi_llm_research_assistant/
├── config/
│   └── developer_llm_config.hocon    # shared LLM fallback config
├── registries/
│   ├── manifest.hocon               # active agent registry
│   ├── multi_llm_research_assistant.hocon
│   └── tools/
│       ├── ddgs_search.hocon
│       └── manifest.hocon
├── requirements.txt
├── ARCHITECTURE.md
├── LICENSE.txt
├── README.md
└── .gitignore
```

This repository is published at:

https://github.com/kumarbikash411/neuro-san-multi_llm_research_assistant

---

## How It Works

The repository defines a Neuro SAN multi-agent system:

- `multi_llm_research_assistant`: frontman orchestrator that routes user requests to the best worker
- `search_worker`: low-cost summarization of search and evidence results
- `synthesis_worker`: high-quality composition and analysis
- `web_search`: live evidence gathering using the `ddgs_search` toolbox

The frontman chooses between search and synthesis based on task intent, while both workers share a common fallback chain defined in `config/developer_llm_config.hocon`.

---

## Dependencies

This project relies on Python packages declared in `requirements.txt`.
The following table describes the main package dependencies used by this repo.

Package | Version | Purpose
--- | --- | ---
leaf-common | >=1.2.44 | Common runtime utilities used by Neuro SAN components
neuro-san | 0.6.69 | Core multi-agent orchestration framework
nsflow | 0.6.16 | Neuro SAN runtime and workflow engine support
pyhocon | >=0.3.60 | HOCON configuration parsing for Neuro SAN manifests
python-dotenv | >=1.2.2,<2.0.0 | `.env` file support for loading environment variables
aiofiles | >=24.1.0 | Asynchronous file operations and I/O convenience
aiohttp | >=3.13.0,<4.0 | Async HTTP client support for external toolbox calls
beautifulsoup4 | >=4.12.0 | HTML parsing for web-based retrieval tools
langchain-mcp-adapters | >=0.1.7,<1.0 | MCP adapter integration for LangChain tools
langchain-openai | >=1.1.9,<2.0 | OpenAI provider integration for Neuro SAN LLMs
langchain-anthropic | >=1.4.3,<2.0 | Anthropic provider integration for fallback support
langchain-google-genai | >=4.2.2,<5.0 | Google Gemini provider integration for fallback support
ddgs | >=9.4.1 | DuckDuckGo-based web search toolbox implementation
rich | >=14.2.0 | Rich text and logging formatting
pyvis | ~=0.3.2 | Network visualization support if visual exports are enabled
timedinput | >=0.1.1 | Command-line timed input utilities used by Neuro SAN tooling
questionary | >=2.0.0 | Interactive CLI prompts for optional setup flows

---

## Dependencies outside the main repo

These external requirements are not installed from `requirements.txt` and must be available separately:

- `OPENAI_API_KEY` — required for direct OpenAI access and for the `gpt-5.2` provider in the shared fallback chain.
- Optional provider credentials for fallback support:
  - `ANTHROPIC_API_KEY` — Anthropic provider support
  - `GOOGLE_API_KEY` — Google Gemini provider support
- Internet access — required for live `ddgs_search` web retrieval and any external LLM API calls.
- A valid OpenAI account and billing plan if using OpenAI models.
- A compatible Python 3.13 environment.

---

## Troubleshooting

**`OPENAI_API_KEY` not found** — Ensure `.env` is in the project root or the variable is exported in your shell.

**HOCON validation error** — Run the validator above and fix any syntax issues in `registries/multi_llm_research_assistant.hocon`.

**Port already in use** — Use a different port by passing Neuro SAN runtime options or setting deployment-specific port arguments if needed.
