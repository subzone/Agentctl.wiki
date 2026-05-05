# Troubleshooting

## "API key not found"

```
error: anthropic API key not found — run `m config` to set it up, or export ANTHROPIC_API_KEY
```

**Fix:** Run `m config` → choose "Add provider" → paste your key. Or set the env var.

## "Model not found"

```
error: 404: model "xyz" not found
```

**Fix:** Check the model name with `/models`. Use `provider/model` format (e.g. `anthropic/claude-sonnet-4-6`).

## Agent won't load (unknown field)

```
error: yaml: unmarshal errors: line 6: field fallback not found
```

**Fix:** Your `m` binary is outdated. Run `brew upgrade subzone/tap/m` or download the latest release.

## TUI looks broken

**Fix:** Ensure your terminal supports 256 colors. Try `/theme minimal` for no colors.

## Shell command times out

Default timeout is 120 seconds. For longer commands (terraform plan, docker build), the agent will see the timeout error and can retry.

## "connection closed" from MCP

**Fix:** Check that the MCP server binary is installed and on PATH. Run `m doctor` to verify.

## Run `m doctor`

Checks everything:
- Config file exists
- API key in keychain
- Model endpoint reachable
- git, grep, rg available
- Session store working

```bash
m doctor
```


## Debug logging

For detailed diagnostics, enable debug mode:

```
» /debug
debug mode ON — raw LLM JSON streaming to stderr
```

Or in REPL mode, redirect to a file:
```bash
m chat coder 2>/tmp/agentctl-debug.log
```

Logs are structured JSON (slog) with timestamps, levels, and context.
