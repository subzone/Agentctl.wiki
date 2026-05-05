# Quick Start

## First run

```bash
m
# Pick a provider (Ollama / Anthropic / OpenAI / Gemini / Alibaba / LiteLLM)
# Paste an API key (or skip for Ollama)
# Done — drops you into a chat
```

## Chat with an agent

```bash
m chat examples/agents/coder.md
m chat devops          # by name if installed
```

## One-shot task

```bash
m run devops "review the Dockerfile"
m run coder "fix the failing test in api/handler.go"
```

## Create your own agent

```bash
m new my-agent
# edit my-agent.md, then:
m chat my-agent
```

## Discover agents

```bash
m list
```

## Install an agent globally

```bash
m install ./my-agent.md
m chat my-agent        # works from anywhere
```
