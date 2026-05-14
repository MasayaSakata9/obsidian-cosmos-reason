---
type: decision
project: cosmos-reason
status: accepted
date: 2026-05-14
tags: [git, obsidian]
---

# Separate Cosmos-Reason Memory Vault

## Context
The Cosmos-Reason source checkout at `/workspace` already contains upstream source code and unrelated working changes.

## Decision
Keep Obsidian research memory in a separate Git repository at `/workspace/obsidian-cosmos-reason`.

## Reason
This avoids mixing notes, prompts, session logs, and decisions with upstream source changes or experiment artifacts.

## Consequences

- The vault can be pushed to `MasayaSakata9/obsidian-cosmos-reason` independently.
- Large artifacts, videos, generated outputs, model weights, and datasets should stay outside the vault.
- Durable research lessons should be written as notes rather than only staying in chat history.

## Links

- [[10_projects/cosmos-reason/index|Cosmos-Reason]]
- [[90_logs/2026-05-14-setup-obsidian-cosmos-reason|Setup obsidian-cosmos-reason]]
