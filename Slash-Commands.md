# Slash Commands

## Full commands

| Command | Shortcut | Effect |
|---------|----------|--------|
| `/exit`, `/quit` | `/x` | Leave the session |
| `/reset` | `/r` | Clear chat history |
| `/compact` | `/c` | Truncate to last 4 exchanges |
| `/undo` | `/u` | Revert most recent fs_write |
| `/models` | `/m` | List available models, pick by number |
| `/models N` | `/m N` | Switch to model #N |
| `/themes` | `/t` | List available themes |
| `/theme <name>` | `/t <name>` | Switch theme |
| `/save [name]` | `/s [name]` | Save session snapshot |
| `/sessions` | — | List saved sessions |
| `/resume <id>` | — | Resume a saved session |
| `/trust` | — | Auto-approve all tools |
| `/trust off` | — | Back to confirmation mode |
| `/debug` | — | Toggle raw LLM trace (REPL only) |
| `/model <p/m>` | — | Switch to specific provider/model |
| `/config` | — | Open config manager |
| `/help` | `/h` | Show all commands |

## Dangerous commands

Even in `/trust` mode, these patterns always require double confirmation:

`rm -rf`, `kubectl delete`, `terraform destroy`, `git push --force`, `drop database`, `shutdown`, and 28 more.
