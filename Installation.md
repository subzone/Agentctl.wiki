# Installation

## macOS (Homebrew — recommended)

```bash
brew tap subzone/tap
brew install subzone/tap/m
```

## macOS (.pkg)

Download from [latest release](https://github.com/subzone/Agentctl/releases/latest) and double-click. Installs to `/usr/local/bin/m`.

## Windows

1. Download `m_*_windows_amd64.zip` from [latest release](https://github.com/subzone/Agentctl/releases/latest)
2. Extract `m.exe`
3. Move to a folder on your PATH (e.g. `C:\Users\you\bin\`)
4. Run `m` from PowerShell or Command Prompt

API keys are stored in Windows Credential Manager. The shell tool uses `cmd.exe`.

## Linux (Debian/Ubuntu)

```bash
sudo dpkg -i m_*_linux_amd64.deb
```

## Linux (other)

```bash
tar -xzf m_*_linux_amd64.tar.gz
sudo mv m /usr/local/bin/
```

## From source

```bash
go install github.com/subzone/Agentctl/cmd/m@latest
```

Requires Go 1.26+.

## Verify

```bash
m --version
m doctor
```

## Bundled agents

All 32 example agents are embedded in the binary. After install:

```bash
m list              # see all available agents (bundled + user-created)
m chat devops       # run a bundled agent by name
m run reviewer "check auth"  # one-shot with a bundled agent
```

Agents are extracted to `~/.config/m/agents/` (Linux) or `~/Library/Application Support/m/agents/` (macOS) on first use. Edit freely — your changes are never overwritten.

To reset a bundled agent: delete it and run again.

## Shell completions

```bash
# bash
m completion bash > /etc/bash_completion.d/m
# zsh
m completion zsh > "${fpath[1]}/_m"
# fish
m completion fish > ~/.config/fish/completions/m.fish
```

## Auto-update

AgentCTL checks GitHub once/day for new releases. If available:

```
↑ update available: v0.0.29 → v0.0.30 (brew upgrade subzone/tap/m)
```
