# Setup and Access

## Local Use

Open this folder as an Obsidian vault:

```text
/workspace/cosmos-reason-brain
```

## Git Setup

This vault is a separate Git repository from `/workspace`.

```bash
cd /workspace/cosmos-reason-brain
git status
```

Expected remote:

```bash
git remote -v
```

If no remote is set:

```bash
git remote add origin git@github.com:MasayaSakata9/cosmos-reason-brain.git
```

## Sync Flow

```bash
git pull --rebase origin main
git add .
git commit -m "Update cosmos-reason notes"
git push origin main
```

