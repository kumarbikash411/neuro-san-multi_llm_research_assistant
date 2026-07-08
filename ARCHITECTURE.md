# Architecture: Multi-LLM Resilient Research Assistant

This repository implements a Neuro SAN multi-agent network designed for resilient research workflows.
The project is built around a task-specific routing strategy that sends low-cost search requests to a fast model,
and synthesis tasks to a stronger model, while retaining provider fallback behavior across available LLMs.

## Core components

- `multi_llm_research_assistant`: the frontman agent.
  - Receives user requests.
  - Chooses whether to call `search_worker` or `synthesis_worker`.
  - Uses `web_search` for live evidence when the request mentions current events or requires up-to-date information.

- `search_worker`
  - Uses a fast/efficient model for search summarization.
  - Configured for low temperature and concise bullet-point summaries.
  - Ideal for tasks such as `scan`, `gather`, `summarize`, and `extract`.

- `synthesis_worker`
  - Uses a stronger model for analysis, synthesis, and narrative composition.
  - Combines evidence from `search_worker` or `web_search` into coherent output.
  - Ideal for tasks such as `synthesize`, `compare`, `write`, and `recommend`.

- `web_search`
  - Implemented as a toolbox integration with `ddgs_search`.
  - Provides live retrieval of web results when the user asks for current events or external evidence.

## Fallback design

The network uses a shared LLM fallback configuration stored in `config/developer_llm_config.hocon`.
That fallback chain allows worker agents to automatically switch providers if one backend is unavailable.

## Data flow

1. User message enters `multi_llm_research_assistant`.
2. The frontman decides the best worker for the request.
3. If needed, `web_search` gathers evidence.
4. `search_worker` produces concise summaries, which can be passed onward.
5. `synthesis_worker` composes a final answer from summarized evidence.
6. Worker-level `llm_config.fallbacks` ensures provider-agnostic resilience.

## Files of interest

- `registries/multi_llm_research_assistant.hocon`
- `registries/manifest.hocon`
- `config/developer_llm_config.hocon`
- `requirements.txt`
- `README.md`

## Validation

Validate the network with:

```bash
ns validate registries/multi_llm_research_assistant.hocon --registry-dir .
```
