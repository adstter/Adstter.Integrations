---
name: skill-name
description: One sentence on what this skill does, followed by the trigger phrases that should activate it (e.g. "Use when the user wants to X, asks about Y, or mentions Z"). This text is how Claude decides to load the skill — make it specific.
allowed-tools: Read, Bash, WebFetch
---

# Skill title

Short paragraph: what this skill helps with and the one source of truth it defers to (always the public wiki: https://github.com/adstter/api_documentation/wiki).

## Before you start

- Public information only. Never hardcode credentials; read them from the user's environment.
- Fetch the relevant wiki page for current specifics; the bundled `reference/` files are condensed snapshots.

## Steps / flows

1. ...
2. ...

## Reference

- `reference/<topic>.md` — condensed quick-reference (public).
- Wiki: <link the relevant page>
