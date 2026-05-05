# Built-in Tools

| Tool | Purpose | Confirmation |
|------|---------|-------------|
| `shell` | Run shell commands | yes |
| `fs_read` | Read a file | no |
| `fs_write` | Create or patch a file | yes (diff preview) |
| `fs_list` | List directory (recursive) | no |
| `git` | Git operations | yes for writes |
| `test_run` | Run project tests | no |
| `web_fetch` | Fetch URL, extract text | no |
| `code_search` | Grep + symbol index | no |
| `delegate` | Call a sub-agent | no |

## code_search

Two modes:

```
→ code_search query="handleAuth" type=text
← src/auth/handler.go:45:func handleAuth...

→ code_search query="Session" type=symbol
← 8 matches:
  type Session — internal/engine/engine.go:82
  func NewSession — internal/engine/engine.go:108
```

Languages indexed: Go, Python, JavaScript, TypeScript, Java, Ruby, Rust, Terraform, Shell.

## web_fetch

Fetches a URL and extracts readable text (strips HTML tags, scripts, styles):

```
→ web_fetch url=https://docs.aws.amazon.com/lambda/latest/dg/welcome.html
← 14.2k bytes
```
