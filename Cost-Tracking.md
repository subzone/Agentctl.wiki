# Cost Tracking

AgentCTL tracks token usage per session and estimates cost based on
published model pricing.

## View Costs

```bash
m cost
```

Output:
```
  SESSION                    MODEL                      IN       OUT      COST
  ─────────────────────────  ─────────────────────────  ────────  ────────  ──────────
  fixing-auth                claude-sonnet-4-6         12.3k    4.2k    $0.10
  _auto_2026-05-06_09-12     deepseek-v3.2             8.1k    2.8k    $0.0052
  refactor-api               gpt-4.1                   45.2k   15.1k    $0.21

  Total: 65.6k in, 22.1k out — $0.32
```

## How It Works

- Token counts are recorded by the engine after each LLM call.
- Costs are estimated using per-million-token rates from published pricing.
- Shows the last 10 sessions.
- Local models (Ollama) show $0.00.

## Supported Models

Pricing is included for:
- **Anthropic**: Claude Sonnet 4, Haiku 4.5, Opus 4
- **OpenAI**: GPT-4o, GPT-4.1, o3, o4-mini
- **Google**: Gemini 2.5 Pro/Flash
- **Alibaba**: Qwen Plus/Max/Turbo, DeepSeek, GLM
- **Ollama**: Always $0.00 (local)

Models not in the pricing table show $0.00 (unknown cost).

## Live Cost in TUI

The TUI header shows a live cost counter during your session:

```
┌─────────────────┐
│ In:  12.3k      │
│ Out:  4.2k      │
│ Cost: $0.0987   │
│ Ctx:  15%       │
└─────────────────┘
```

## Tips

- Use `m pipe` with cheaper models for simple tasks: `m pipe -m openai/gpt-4.1-nano "summarize"`
- Use `/compact` in chat to reduce context (and cost) when history grows large.
- Fallback models auto-switch on rate limit — the fallback may be cheaper or more expensive.
