---
name: cloud-setup-guide
description: Generate and guide the application of a Claude Code cloud (claude.ai/code) environment setup script from scratch. Use when the user wants to set up a Claude Code cloud environment for a repo, says "set up cloud environment", "configure Claude Code cloud", "I need a setup script for claude.ai/code", "bootstrap the web sandbox", or is starting Claude Code cloud sessions on a repo for the first time. Not for local CLI setup, CI/CD, or updating an existing setup script (use update-cloud-setup for that).
---

# Cloud Setup Guide

Generates a Claude Code cloud (claude.ai/code) **Setup script** for a repository from scratch, and walks the user through applying it. Claude Code cannot programmatically write to claude.ai/code environment settings — the last step is always a guided manual paste.

Background reading before generating anything: `../../reference/SETUP_GUIDE.md` (principles: relative paths only, gate cloud-only steps on `CLAUDE_CODE_REMOTE`, `|| true` on non-critical commands, keep total runtime under ~5 minutes) and `../../reference/TESTING_GUIDE.md` (how to validate a script before handing it to the user).

## Workflow

### 1. Scan the repository

Look for, in this order, and note what's present:
- `package.json` → Node.js deps, package manager (check for `pnpm-lock.yaml` / `yarn.lock` / `package-lock.json`)
- `requirements.txt`, `pyproject.toml`, `Pipfile` → Python deps
- `Dockerfile`, `docker-compose.yml` → images/services to pull or start
- `.github/workflows/*.yml` → CI steps that hint at required tools (useful signal for what "correct" setup looks like)
- Other framework configs (`go.mod`, `Cargo.toml`, `Gemfile`, etc.)

### 2. Check GitHub integration

- Is a GitHub connector/App installed for this account? If multiple are available, ask which one to use.
- Confirm it has access to this repo (don't assume).

### 3. Ask what's needed — interactively, one question at a time per Bunty's global preference

- "Here's what I found in the repo: [summary]. Which of these should the cloud setup script install/prepare?"
- "Any additional packages, CLI tools, or services the cloud session needs?"
- "Do you need Docker images pulled (`docker compose pull`) or containers started?"
- "Any custom setup steps beyond dependency installation?"

Don't guess these — a wrong assumption here means a broken cloud session days later.

### 4. Generate the script

Base it on `../../templates/setup-script-template.sh`. Always:
- Gate cloud-only steps behind `if [ "$CLAUDE_CODE_REMOTE" = "true" ]; then ... fi`
- Use only relative paths, or `$CLAUDE_PROJECT_DIR`
- Append `|| true` to non-critical/best-effort commands
- Keep it well under 5 minutes of runtime (flag to the user if their ask risks exceeding this — recommend a `SessionStart` hook instead for genuinely long-running tasks)

Ask the user whether they want **inline** (paste directly into the Setup script field — most reliable on first cloud session) or **file-based** (commit `scripts/web-setup.sh`, reference it as `bash scripts/web-setup.sh` — better for complex/reusable setups, but has caching delays on first cloud session). Recommend inline for anything under ~15 lines, file-based otherwise.

### 5. Validate before handing off

If a file-based script was generated, run it locally in both modes to catch syntax errors before the user pastes anything:
```bash
bash scripts/web-setup.sh
CLAUDE_CODE_REMOTE=true bash scripts/web-setup.sh
```
If `../../tools/test-setup.sh` is available in the target repo (or can be copied in), offer to run it for fuller coverage.

### 6. Guide the user through manual application

Claude Code cannot write to claude.ai/code environment config via API — always end with these exact steps, filled in with the generated script:

```
Your setup script is ready.

To apply it:
1. Go to https://claude.ai/code
2. Click the cloud icon (top right) showing your environment name
3. Select "Add environment" or edit an existing one
4. Scroll to the "Setup script" field
5. Paste this:

[GENERATED SCRIPT]
```

Also give a copy-paste test command:
```bash
CLAUDE_CODE_REMOTE=true bash scripts/web-setup.sh
```

## Boundaries

- Never claim the script has been applied to the cloud environment — it hasn't, and can't be, until the user pastes it.
- If the repo already has a `scripts/web-setup.sh` or equivalent, stop and point the user to `/update-cloud-setup` instead — this skill is for first-time setup only.
