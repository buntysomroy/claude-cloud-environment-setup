---
name: update-cloud-setup
description: Update an existing Claude Code cloud (claude.ai/code) environment setup script as project requirements evolve. Use when the user says "update the cloud setup", "add a dependency to the web setup script", "the cloud environment needs X now", or a repo's dependencies/tools changed and its existing scripts/web-setup.sh (or equivalent) is now stale. Not for first-time setup (use cloud-setup-guide for that).
---

# Update Cloud Setup

Merges new requirements into an **existing** Claude Code cloud setup script, shows a diff, and walks the user through re-applying it. Like `cloud-setup-guide`, this cannot write to claude.ai/code environment settings directly — it ends in the same guided manual-paste step.

Background reading: `../../reference/SETUP_GUIDE.md` and `../../reference/TESTING_GUIDE.md`.

## Workflow

### 1. Find and read the existing setup

Look for, in order: `scripts/web-setup.sh`, any other file the user points to, or ask the user to paste the current Setup script field contents if nothing is committed to the repo.

### 2. Analyze current state

Parse what's already there: which tools/packages are installed, what's gated behind `CLAUDE_CODE_REMOTE`, what's inline vs file-based. Summarize this back to the user before proposing changes — don't skip straight to a diff.

### 3. Ask what's changing — one question at a time

- "What new tools or dependencies need to be added?"
- "Anything in the current script that's no longer needed?"
- "Any existing steps that need updating (version bumps, changed commands)?"

### 4. Merge and show a diff

Preserve everything still valid. Add new requirements following the same conventions as the original (relative paths, `CLAUDE_CODE_REMOTE` gating, `|| true` on non-critical steps). Remove only what the user confirmed is deprecated.

Show the change explicitly before applying:
```
Current setup:
[EXISTING]

Proposed changes:
+ apt install -y new-tool
- remove old-dependency

New setup:
[MERGED VERSION]
```

### 5. Validate

Same as `cloud-setup-guide` step 5 — run locally in both `CLAUDE_CODE_REMOTE=true` and unset before handing off. If the repo has `tools/test-setup.sh` (or the target repo's equivalent), run it.

### 6. Guide the user through re-applying

Same manual-paste flow as `cloud-setup-guide` step 6: claude.ai/code → cloud icon → edit environment → Setup script field → paste the merged script. If the script is file-based and unchanged in structure (just dependencies added), remind the user no re-paste is needed if the Setup script field already references `bash scripts/web-setup.sh` — only inline scripts require re-pasting on every change.

## Boundaries

- Never claim the update has been applied to the cloud environment until the user confirms they pasted it.
- If no existing setup script/config can be found anywhere, stop and point the user to `/cloud-setup-guide` instead — this skill is for maintenance, not first-time creation.
