> *This page is auto-generated from the plugin's README.*
> *Do not edit directly — changes will be overwritten on the next sync.*

# KeePass Credential Manager

KeePassXC Credential Manager for Claude Code. Exposes a KeePass `.kdbx` vault via 10 MCP tools, authenticated by YubiKey HMAC-SHA1 challenge-response.

## Summary

keepass-cred-mgr gives Claude Code direct, audited access to a KeePass vault for credential retrieval, storage, and rotation. Instead of pasting secrets into conversation or hardcoding them in config files, Claude reads credentials from the vault and writes them to their intended destination (`.env` files, SSH configs, SDK setups) without ever displaying them.

Unlocking the vault starts a persistent `keepassxc-cli open` REPL process — one YubiKey touch per session. All subsequent tool calls use that session without re-authenticating. A background poller watches for YubiKey removal and locks the vault after a configurable grace period.

## Principles

**[P1] Physical Presence Gates All Access**: The vault opens only after a YubiKey touch. No password fallback, no auto-unlock.

**[P2] Secrets Never Surface**: Returned credentials are written directly to their destination. They never appear in conversation output, comments, or logs.

**[P3] Soft Delete, No Destruction**: Claude can create entries and deactivate them, but cannot overwrite or delete.

**[P4] Tags Define the Perimeter**: Entries tagged `AI RESTRICTED` are blocked from all AI access. Entries tagged `READ ONLY` block write operations but remain readable.

**[P5] Audit Everything That Returns a Secret**: Every secret-returning call writes a structured JSONL record.

## Features

- 10 MCP tools: auth, 5 read, 4 write
- Credential-type skills for cPanel, FTP/SFTP, SSH keys, Brave Search API, Anthropic API
- Guided rotation via `/keepass-rotate`
- Structured JSONL audit log
- Unlock failure diagnostics

## Requirements

- Python 3.12+
- KeePassXC (`keepassxc-cli`)
- YubiKey Manager (`ykman`)
- YubiKey 5 with HMAC-SHA1 challenge-response on slot 2

## Installation

```
/plugin marketplace add L3DigitalNet/Claude-Code-Plugins
/plugin install keepass-cred-mgr@l3digitalnet-plugins
```
