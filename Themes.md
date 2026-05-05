# Themes

9 built-in themes. Switch with `/theme <name>` or `/t <name>`.

| Theme | Description |
|-------|-------------|
| `matrix` | Green on black, hacker style |
| `default` | Clean blue accents |
| `minimal` | No colors |
| `nord` | Arctic bluish-gray |
| `dracula` | Dark, high contrast |
| `gruvbox` | Warm retro |
| `tokyonight` | Clean dark |
| `catppuccin` | Soothing pastel |
| `solarized` | Precision terminal |

## Switching

```
» /themes        # list all
» /t dracula     # switch
```

Persists across sessions.

## Custom themes

Create `~/.config/m/theme.yaml`:

```yaml
name: my-theme
banner: "#ff6600"
user: "#00ff00"
assistant: "#ffffff"
tool: "#888888"
error: "#ff0000"
dim: "#555555"
```
