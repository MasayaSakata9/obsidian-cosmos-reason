---
type: log
project: cosmos-reason
status: complete
date: 2026-05-14
tags: [memory, codex, obsidian]
---

# 2026-05-14 Enable Persistent Codex Memory

## Context
The user asked for Codex to write conversation outcomes, results, and research results into the Obsidian vault, then automatically refer to that memory so future sessions behave with human-like continuity.

## Completed

- Added `00_context/` as the persistent context entrypoint.
- Added `user-profile.md` for durable user preferences.
- Added `current-context.md` for active state, constraints, and next actions.
- Updated `AGENTS.md` with read-before-work and write-after-meaningful-work rules.
- Added a root `/workspace/AGENTS.md` pointer so future sessions starting in `/workspace` can find this vault.

## Findings

- The most reliable local mechanism is explicit Codex instructions plus stable context files.
- The vault should store distilled memory, not raw full chat transcripts.
- Human-like continuity should be implemented as disciplined context recovery, not by claiming actual human memory.

## Decisions

- Use `00_context/` as the first-read memory layer.
- Continue using `90_logs/`, `30_findings/`, and `40_decisions/` for durable outputs.

## Next Actions

- Keep `00_context/current-context.md` updated whenever the working state changes.
- Distill recurring lessons into `30_findings/`.
- Push the vault to GitHub once authentication is available.

