# MCP Integrations

AgentCTL supports all three MCP transports:

| Transport | How it works |
|-----------|-------------|
| `stdio` | Spawns subprocess, JSON-RPC over stdin/stdout |
| `http` | POST JSON-RPC to URL, get response |
| `sse` | POST JSON-RPC, receive via Server-Sent Events |

## Quick Setup

```bash
# List available MCP servers
m mcp list

# Check what's installed
m mcp status

# Install + configure (installs binary, prompts for credentials)
m mcp setup github
m mcp setup jira
m mcp setup confluence

# Auto-setup ALL servers an agent needs
m mcp setup developer-hub
```

Credentials are stored in the OS keychain. Never in plaintext.

## Defining an MCP server

```yaml
---
name: github
type: mcp_server
transport: stdio
command: ["mcp-server-github"]
tool_prefix: github
env:
  GITHUB_TOKEN: ${secret:github-token}
install:
  npm: "@modelcontextprotocol/server-github"
---
```

The `install:` field tells `m mcp setup` how to install the binary:

```yaml
install:
  pip: mcp-server-atlassian     # pip install
  npm: "@org/mcp-server"        # npm install -g
  brew: mcp-server-name         # brew install
```

## Environment variables

| Syntax | Meaning |
|--------|--------|
| `${secret:name}` | Stored in OS keychain, prompted during `m mcp setup` |
| `${env:NAME}` | Read from environment variable |

## HTTP example

```yaml
---
name: datadog
type: mcp_server
transport: http
url: https://mcp.datadoghq.com/api/v1
tool_prefix: datadog
env:
  DD_API_KEY: ${secret:datadog-api-key}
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
mcp: [github, jira, confluence]
```

Tools are namespaced: `github__create_pull_request`, `jira__get_issue`, `confluence__create_page`.

## Bundled MCP definitions

| Server | Transport | Install | Purpose |
|--------|-----------|---------|--------|
| `github` | stdio | npm | PRs, issues, repos |
| `jira` | stdio | pip | Issue management |
| `confluence` | stdio | pip | Documentation |
| `datadog` | http | — | Monitoring, alerts |
| `slack` | sse | — | Channels, messages |
