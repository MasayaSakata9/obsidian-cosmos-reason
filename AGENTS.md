# Codex Research Memory Instructions

This repository is an Obsidian vault used as an external research memory for Cosmos-Reason sessions and human review.

## Operating Rules

- At the start of every Cosmos-Reason session, read `00_context/index.md`, `00_context/current-context.md`, `00_context/user-profile.md`, `10_projects/cosmos-reason/index.md`, and the latest notes in `90_logs/`.
- Treat those notes as persistent memory, not as optional documentation.
- Use the memory to preserve continuity: remember user preferences, prior decisions, failed attempts, current blockers, and next actions.
- When the user asks for research, investigation, coding results, or decisions, write durable outcomes back to this vault before finishing when the information will help a future session.
- Do not write a verbatim full chat transcript by default. Summarize intent, actions, results, decisions, and unresolved questions.
- Use this vault to record important research trails, findings, failed attempts, assumptions, decisions, and next actions.
- Before changing notes, run `git pull` when network authentication is available.
- After adding or updating meaningful notes, commit and push the changes when GitHub authentication is available.
- Never record secrets, API keys, passwords, access tokens, private keys, credentials, or credential-like values.
- Prefer Markdown notes that are useful to a future Codex session without needing the original chat context.
- Use lowercase kebab-case filenames when practical.
- Keep notes concise, factual, and dated when they describe session work.
- New notes should use frontmatter properties from the relevant template.
- Set `type`, `project`, `status`, and `date` when applicable.
- Prefer vault-root wikilinks for cross-folder links, using paths like `30_findings/example`.
- Distill durable lessons from `90_logs/` into `30_findings/` or `40_decisions/` when they will help future sessions.

## Vault Structure

- `00_inbox/`: unorganized notes and quick captures.
- `00_context/`: persistent user, project, and session context that should be read before work.
- `10_projects/`: project-specific research trails and work logs.
- `20_references/`: summaries of papers, documentation, articles, repositories, and external sources.
- `30_findings/`: reusable findings, hypotheses, lessons, and patterns.
- `40_decisions/`: decisions, tradeoffs, rejected approaches, and reasons.
- `90_logs/`: Codex session logs and handoff summaries.
- `templates/`: reusable note templates.

## Default Note Format

Use the template in `templates/default-note.md` unless another structure is clearly better for the note.
Use the more specific templates for source summaries, findings, decisions, session logs, or experiments when they fit.

## Memory Write Policy

Write to this vault when any of these happen:

- The user gives a durable preference, naming convention, workflow preference, or constraint.
- A setup step succeeds or fails in a way future sessions should remember.
- A research result, code path, command, benchmark, or prompt behavior will likely be reused.
- A decision is made, rejected, renamed, or superseded.
- A blocker remains unresolved and needs future follow-up.

Use these destinations:

- `00_context/user-profile.md`: durable user preferences and collaboration style.
- `00_context/current-context.md`: current working state, active blockers, and next actions.
- `90_logs/`: dated session summaries.
- `30_findings/`: reusable lessons and research results.
- `40_decisions/`: decisions and tradeoffs.

Before final response, update `00_context/current-context.md` when the working state changed materially.

Session logs should be prefixed with the date, for example:

```text
2026-05-14-setup-obsidian-cosmos-reason.md
```

## Note Quality Checklist

- Include enough context for a future session to understand why the note exists.
- Separate observations from decisions.
- Record rejected or failed approaches when they could prevent repeated work.
- End with concrete next actions when follow-up is needed.
- Link durable project work through the relevant folder index notes.
- Check notes before commit to ensure no secrets or credentials were written.
- Keep `status` current enough for dashboards and Bases views to be useful.
