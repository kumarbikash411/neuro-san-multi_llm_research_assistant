# Multi-LLM Resilient Research Assistant

This repository contains a Neuro SAN multi-agent network designed to showcase:

- Task-based routing between multiple LLMs
- Live web research using a `web_search` toolbox
- Automatic provider fallback using a shared `llm_config`
- Explicit separation between search summarization and synthesis

## How it works

The network includes three main agents:

- `multi_llm_research_assistant`
  - Routes requests based on the user intent.
  - Calls `search_worker` for search-focused tasks.
  - Calls `synthesis_worker` for high-quality analysis.
  - Uses `web_search` for current-event or evidence-based questions.

- `search_worker`
  - Configured for speed and concise summaries.
  - Uses a lower-cost, efficient model.

- `synthesis_worker`
  - Configured for strong composition and analysis.
  - Uses a higher-capability model.

## Usage

1. Set `AGENT_MANIFEST_FILE` to the manifest in this repo.
2. Run the server or validation commands.
3. Query the frontman agent with a research task.

Example validation:

```bash
ns validate registries/multi_llm_research_assistant.hocon --registry-dir .
```
