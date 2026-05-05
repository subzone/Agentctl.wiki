# PII Guardrails

Protect sensitive data from being sent to LLM providers.

## Configuration

Add to your agent `.md` frontmatter:

```yaml
pii_guard: redact
```

## Modes

| Mode | Behavior |
|------|----------|
| `redact` | Replace PII with placeholders before sending to LLM |
| `warn` | Show what was detected, send anyway |
| `off` | No scanning (default) |

## What's detected

| Type | Example | Placeholder |
|------|---------|-------------|
| Email | john@example.com | `<EMAIL>` |
| Phone | 555-123-4567 | `<PHONE>` |
| SSN | 123-45-6789 | `<SSN>` |
| Credit card | 4111-1111-1111-1111 | `<CREDIT_CARD>` |
| IPv4 | 192.168.1.100 | `<IP_ADDRESS>` |
| AWS key | AKIAIOSFODNN7EXAMPLE | `<AWS_KEY>` |
| API key | sk-abc123..., ghp_... | `<API_KEY>` |
| JWT | eyJhbG... | `<JWT_TOKEN>` |
| Private key | -----BEGIN PRIVATE KEY----- | `<PRIVATE_KEY>` |
| Password | password: hunter2 | `<PASSWORD_REDACTED>` |

## Session toggle

```
» /pii
PII guard ON — sensitive data will be redacted before sending to LLM

» /pii off
PII guard OFF
```

## Example

```
» send report to john@example.com, account 4111-1111-1111-1111
⚠️  PII detected: email, credit_card
```

With `redact` mode, the LLM receives:
```
send report to <EMAIL>, account <CREDIT_CARD>
```

## When to use

- Working with production data or logs
- Agents that process customer information
- Compliance requirements (HIPAA, GDPR, PCI-DSS)
- Any time you don't want real PII reaching a third-party API
