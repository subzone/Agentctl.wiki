# Sessions & Persistence

## Autosave

Sessions are automatically saved after every step. Encrypted with AES-256-GCM, key stored in OS keychain.

```
macOS: ~/Library/Application Support/m/sessions/
Linux: ~/.config/m/sessions/
```

## Commands

| Command | Effect |
|---------|--------|
| `/save` | Save with timestamp |
| `/save fixing-auth` | Save with name |
| `/sessions` | List all saved (shows first message) |
| `/resume 1` | Resume by number |
| `/resume _autosave` | Resume last autosave |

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
