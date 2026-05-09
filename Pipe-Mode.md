# Pipe Mode

`m pipe` turns AgentCTL into a Unix filter: read stdin, apply an instruction, write to stdout.

## Basic Usage

```bash
m pipe "instruction" < input.txt > output.txt
```

Or with pipes:

```bash
cat file.txt | m pipe "instruction"
```

## Examples

### Explain errors
```bash
cat error.log | m pipe "explain this error and suggest a fix"
```

### Generate commit messages
```bash
git diff --staged | m pipe "write a conventional commit message for these changes"
```

### Analyze infrastructure
```bash
kubectl get pods -A | m pipe "which pods are unhealthy and why?"
terraform plan | m pipe "summarize the changes and flag any risks"
```

### Code review
```bash
git diff main..feature | m pipe "review this diff for bugs and security issues"
```

### Transform data
```bash
cat data.csv | m pipe "convert to JSON"
cat config.yaml | m pipe "add resource limits to all containers"
```

### Chain with other tools
```bash
# Review → fix pipeline
m run reviewer "check auth" | m pipe "create a TODO list from these issues"

# Multi-step analysis
kubectl logs deploy/api --tail=100 | m pipe "extract error patterns" | m pipe "suggest fixes"
```

## Options

| Flag | Description |
|------|-------------|
| `-m`, `--model` | Override model (e.g. `anthropic/claude-sonnet-4-6`) |

## Notes

- If stdin is empty, only the instruction is sent to the LLM.
- No tools are available in pipe mode — it's pure text in, text out.
- Uses your configured default model (or `M_MODEL` env var).
- Output goes to stdout; status/errors go to stderr.
- Exit code 0 on success, non-zero on error.
