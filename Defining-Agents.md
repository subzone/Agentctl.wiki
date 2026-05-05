# Defining Agents

An agent is one Markdown file with YAML frontmatter:

```yaml
---
name: devops
type: agent
model: anthropic/claude-sonnet-4-6
fallback:
  - anthropic/claude-haiku-4-5-20251001
  - openai/gpt-4.1
tools:
  - shell
  - fs_read
  - fs_write
  - fs_list
  - git
  - test_run
  - web_fetch
  - code_search
temperature: 0.3
thinking_phrases:
  - "analyzing"
  - "reading code"
---
You are a DevOps engineer. Your system prompt goes here.
```

## Fields

| Field | Required | Description |
|-------|----------|-------------|
| `name` | yes | Agent identifier |
| `type` | yes | Must be `agent` |
| `model` | yes | `provider/model` format |
| `fallback` | no | List of fallback models (tried on 429) |
| `tools` | no | Which tools the agent can use |
| `mcp` | no | MCP servers to connect |
| `temperature` | no | 0.0–1.0 |
| `max_tokens` | no | Max output tokens |
| `thinking_phrases` | no | Custom spinner text |

## Fallback models

When the primary model returns 429 (rate limit), the agent tries each fallback in order:

```yaml
fallback:
  - anthropic/claude-haiku-4-5-20251001
  - openai/gpt-4.1
```

## Thinking phrases

Customize the spinner text (useful for non-English agents):

```yaml
thinking_phrases:
  - "razmišljam"
  - "čekaj bre"
  - "tražim bug"
```
