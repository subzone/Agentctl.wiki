# @file Context

Reference files directly in your chat prompt with `@path`. The file content
is automatically inlined into the message — no tool call round-trip needed.

## Usage

```
» @src/handler.go fix the nil pointer on line 42
  included: src/handler.go
```

The agent sees the full file content as part of your message and can
immediately work on it.

## Multiple Files

```
» @Dockerfile @docker-compose.yml optimize for smaller image size
  included: Dockerfile, docker-compose.yml
```

## Path Resolution

- Paths are relative to your current working directory.
- Supports `./`, `../`, and nested paths: `@src/api/handler.go`
- File must exist and be readable.
- If the file doesn't exist, the `@reference` is left as-is (not expanded).

## When to Use

| Scenario | Use @file | Use fs_read tool |
|----------|-----------|-----------------|
| You know exactly which file to discuss | ✅ | |
| Agent needs to explore/discover files | | ✅ |
| Quick "look at this" reference | ✅ | |
| Agent reads files as part of its workflow | | ✅ |

## How It Works

1. Before your message is sent to the LLM, `@path` references are detected.
2. Each referenced file is read from disk.
3. The `@path` is replaced with the file content wrapped in a code block.
4. The expanded message (with file contents) is sent to the engine.

This means the file content counts toward your context window, but you
save the latency of a tool call.

## Works In

- ✅ REPL mode (line-oriented chat)
- ✅ TUI mode (bubbletea full-screen)
- ❌ `m pipe` (use stdin instead)
- ❌ `m run` (use the task argument instead)
