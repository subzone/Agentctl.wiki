# Sessions & Persistence

## Autosave

Sessions are automatically saved after every step. Encrypted with AES-256-GCM, key stored in OS keychain.

```
macOS: ~/Library/Application Support/m/sessions/
Linux: ~/.config/m/sessions/
Windows: %APPDATA%/m/sessions/
```

## Chat Commands

| Command | Effect |
|---------|--------|
| `/save` | Save with timestamp |
| `/save fixing-auth` | Save with name |
| `/sessions` | List all saved (shows first message) |
| `/resume 1` | Resume by number |
| `/resume _autosave` | Resume last autosave |

## CLI Session Management

```bash
# List all saved sessions
m session list

# Export to JSON (for analysis, backup, sharing)
m session export _autosave --format json --output session.json

# Export to Markdown (for documentation)
m session export fixing-auth --format markdown --output review.md

# Delete a session
m session delete old-session
```

## Export Formats

**JSON** — full structured data including tool calls, token counts, model info.
Useful for programmatic analysis or feeding into other tools.

**Markdown** — human-readable format with turns, tool calls, and results.
Useful for documentation, code review, or sharing with teammates.

## History rotation

Autosave rotates — before overwriting, the old session is backed up as `_auto_2026-05-04_14-30-05`. Last 10 backups are kept.

## Graceful shutdown

When you press Ctrl+C or the process receives SIGTERM, the session is automatically saved before exit. No data is lost.

## Crash recovery

If the app crashes, your session is already saved:

```
» /sessions
  1) _autosave — fix the failing test in api/handler.go...
» /resume 1
resumed session _autosave (12 messages)
```
