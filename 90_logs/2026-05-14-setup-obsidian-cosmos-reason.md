---
type: log
project: cosmos-reason
status: complete
date: 2026-05-14
tags: [setup, obsidian, git]
---

# 2026-05-14 Setup obsidian-cosmos-reason

## Context
Created an Obsidian vault for Cosmos-Reason work on an SSH host where the source checkout is already active and contains other work.

## Completed

- Created `/workspace/obsidian-cosmos-reason` as a separate Obsidian vault and Git repository.
- Added `obsidian-cosmos-reason/` to the parent repository local exclude file so it does not appear as parent repo work.
- Adapted the folder structure from `MasayaSakata9/obsidian-research`.
- Added initial project, decision, index, template, and dashboard notes.

## Findings

- This SSH environment does not have `ssh` or `gh` installed.
- GitHub private repository access requires a PAT through HTTPS in this environment.
- GitHub tokens and credentials must not be written into notes.

## Decisions

- Use the same research-memory structure as `obsidian-research`.
- Keep Cosmos-Reason source changes and research memory in separate repositories.

## Blockers

- Initial push to GitHub requires the target repository and valid authentication.

## Next Actions

- Revoke any PATs pasted into chat after use.
- Create or confirm `MasayaSakata9/obsidian-cosmos-reason` on GitHub.
- Push the local vault.
- Start baseline environment and inference logs.

## Links

- [[10_projects/cosmos-reason/index|Cosmos-Reason]]
- [[40_decisions/2026-05-14-separate-cosmos-reason-memory-vault|Separate Cosmos-Reason memory vault]]
