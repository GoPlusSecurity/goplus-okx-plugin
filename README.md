# GoPlus OKX Plugin

This repository contains a pure Skill plugin for the OKX Plugin Store, submitted for GoPlus Security.

The plugin enables AI agents to run read-only Web3 security checks with GoPlus Security APIs, including EVM token security, malicious address checks, phishing website detection, NFT security, approval risk checks, and Solana/Sui token security.

## Structure

```text
skills/goplus-security/
├── .claude-plugin/plugin.json
├── plugin.yaml
├── SKILL.md
├── SUMMARY.md
└── LICENSE
```

## Credentials

The skill expects GoPlus API credentials in environment variables:

```bash
export GOPLUS_API_KEY="your_app_key"
export GOPLUS_API_SECRET="your_app_secret"
```

## Safety

This plugin is read-only. It does not sign transactions, broadcast transactions, transfer assets, revoke approvals, or handle private keys.
