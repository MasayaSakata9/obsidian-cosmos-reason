# Codex Research Memory Instructions

This repository is an Obsidian vault used as an external research memory for Cosmos-Reason sessions and human review.

## Operating Rules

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
- `10_projects/`: project-specific research trails and work logs.
- `20_references/`: summaries of papers, documentation, articles, repositories, and external sources.
- `30_findings/`: reusable findings, hypotheses, lessons, and patterns.
- `40_decisions/`: decisions, tradeoffs, rejected approaches, and reasons.
- `90_logs/`: Codex session logs and handoff summaries.
- `templates/`: reusable note templates.

## Default Note Format

Use the template in `templates/default-note.md` unless another structure is clearly better for the note.
Use the more specific templates for source summaries, findings, decisions, session logs, or experiments when they fit.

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
