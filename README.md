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
