# Neuro SAN Multi-LLM Resilient Research Assistant

This repository contains a minimal Neuro SAN agent network for a resilient research assistant.

## Included files

- `registries/multi_llm_research_assistant.hocon`
- `registries/manifest.hocon`
- `registries/tools/manifest.hocon`
- `registries/tools/ddgs_search.hocon`
- `config/developer_llm_config.hocon`
- `requirements.txt`
- `ARCHITECTURE.md`
- `LICENSE.txt`
- `.gitignore`

## Overview

The `multi_llm_research_assistant` network routes user requests to a fast search worker or a stronger synthesis worker.
It uses `ddgs_search` for live web search and shared `llm_config` fallback behavior in `config/developer_llm_config.hocon`.

## Dependencies

Package	Version	Purpose
leaf-common	>=1.2.44	Common runtime utilities used by Neuro SAN components
neuro-san	0.6.69	Core multi-agent orchestration framework
nsflow	0.6.16	Neuro SAN runtime and workflow engine support
pyhocon	>=0.3.60	HOCON configuration parsing for Neuro SAN manifests
python-dotenv	>=1.2.2,<2.0.0	.env file support for loading environment variables
aiofiles	>=24.1.0	Asynchronous file operations and I/O convenience
aiohttp	>=3.13.0,<4.0	Async HTTP client support for external toolbox calls
beautifulsoup4	>=4.12.0	HTML parsing for web-based retrieval tools
langchain-mcp-adapters	>=0.1.7,<1.0	MCP adapter integration for LangChain tools
langchain-openai	>=1.1.9,<2.0	OpenAI provider integration for Neuro SAN LLMs
langchain-anthropic	>=1.4.3,<2.0	Anthropic provider integration for fallback support
langchain-google-genai	>=4.2.2,<5.0	Google Gemini provider integration for fallback support
ddgs	>=9.4.1	DuckDuckGo search toolbox
rich	>=14.2.0	Rich text and logging formatting
pyvis	~=0.3.2	Network visualization support if visual exports are enabled
timedinput	>=0.1.1	CLI timed input utilities used by Neuro SAN tooling
questionary	>=2.0.0	Interactive CLI prompts


## Dependencies outside main repo

OPENAI_API_KEY — required for OpenAI access and the gpt-5.2 provider in the shared fallback chain
Optional fallback provider credentials:
ANTHROPIC_API_KEY — for Anthropic support
GOOGLE_API_KEY — for Google Gemini support

Internet access — required for live ddgs_search web retrieval and external LLM API calls

A valid OpenAI account and billing plan if using OpenAI models

Python 3.13 environment

## Usage

1. Install dependencies:

```bash
pip install -r requirements.txt
```

2. Validate the network:

```bash
ns validate registries/multi_llm_research_assistant.hocon --registry-dir .
```

3. Run the network:

```bash
ns run --manifest registries/manifest.hocon
```

## Notes

Set provider API keys in environment variables supported by `config/developer_llm_config.hocon`.
