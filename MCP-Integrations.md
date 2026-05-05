# MCP Integrations

AgentCTL supports all three MCP transports:

| Transport | How it works |
|-----------|-------------|
| `stdio` | Spawns subprocess, JSON-RPC over stdin/stdout |
| `http` | POST JSON-RPC to URL, get response |
| `sse` | POST JSON-RPC, receive via Server-Sent Events |

## Defining an MCP server

```yaml
---
name: github
type: mcp_server
transport: stdio
command: ["mcp-server-github"]
tool_prefix: github
env:
  GITHUB_TOKEN: ${GITHUB_TOKEN}
---
```

## HTTP example

```yaml
---
name: datadog
type: mcp_server
transport: http
url: https://mcp.datadoghq.com/api/v1
tool_prefix: datadog
env:
  DD_API_KEY: ${DD_API_KEY}
---
```

## SSE example

```yaml
---
name: slack
type: mcp_server
transport: sse
url: https://mcp.slack.com/sse
tool_prefix: slack
---
```

## Using in an agent

```yaml
mcp: [github, jira]
```

Tools are namespaced: `github__create_issue`, `jira__get_issue`.
