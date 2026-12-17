---
name: scope-fence-and-skip-discipline
description: >-
  Use before starting an AI-assisted coding, editing, or refactoring task to
  define allowed file paths, reduce drive-by edits, and avoid unnecessary tool
  or model calls.
---

# Scope Fence & Skip Discipline

Use this skill at the start of a coding or editing task to keep AI changes minimal, auditable, and reversible.

**Prerequisite:** Start from a committed working version in git (`git status -s -uall` clean). Confirm sensitive files (such as `.env`) are **not tracked** (`git ls-files .env` empty) as well as listed in `.gitignore` — adding an already-tracked file to `.gitignore` does not untrack or protect it. Stage reviewed baseline files individually (`git add path/to/file`, inspect `git diff --cached`, commit), then record the verified starting commit SHA (stop if `git rev-parse` fails, and retain that SHA across fresh sessions):

```powershell
# PowerShell
$base = git rev-parse --verify HEAD
```

```bash
# Bash
base=$(git rev-parse --verify HEAD)
```

## 1. Load Only What the Task Needs

- Read the files the task names first.
- Open one extra reference only when the task can't be done without it, and say which one and why.
- Don't run extra tools or model calls to answer something a plain file read or command already answers.

## 2. Lock the Blast-Radius Fence Before Editing

Write down two lists before changing line 1:
- **Allowed paths:** Exact 1–5 files permitted to change for this task.
- **Protected / Hands-off paths:** Everything else — especially lockfiles, build scripts, auth/security guards, database migrations, CI workflows, and existing test assertions unless explicitly authorized.

Hard rules during editing:
- Do **not** create, delete, rename, edit, reformat, or "improve" any file outside the allowed paths. If an extra file is genuinely required, **stop and ask** first.
- Require explicit user approval before **any Git state-changing command** (`reset`, `checkout`, `restore`, `clean`, `stash`, `add`, `commit`, `push`, `merge`, or `rebase`), package installs, deploys, or database changes.
- If an unwanted uncommitted attempt needs parking (after user approval and confirming a base commit exists): clear `$saved` / `saved` first (`$saved = $null` in PowerShell; `unset saved` in Bash), record `$before` / `before` (`git rev-parse --verify -q 'stash@{0}'`), run `git stash push --include-untracked -m "wip-backup"` and verify it exits `0`, capture `$candidate` / `candidate` (`git rev-parse --verify -q 'stash@{0}'`), and assign `$saved = $candidate` / `saved="$candidate"` **only** when `$candidate` is nonempty and differs from `$before` (otherwise stop with a nonzero error and leave `$saved` unset). Keep restore as a separate step that checks `$saved` is assigned before running (`if (-not $saved) { throw "Assign saved stash SHA first." }; git stash apply "$saved"` in PowerShell; `test -n "$saved" && git stash apply "$saved"` in Bash); avoid bare `git stash pop`. Remind the user that `git stash` does **not** save untracked ignored files or commits already made.

## 3. Keep Moves and Behavior Changes Separate

- Never mix a file move or formatting cleanup with a bug fix or feature in the same commit.
- A move-only commit should preserve identical behavior and pass the exact same checks before and after.

## 4. Mandatory Git Audit Before Handoff

A prompt is a request, not a lock. Restore your recorded `$base` / `base` SHA in your shell, then inspect **all five change surfaces** separately:

```bash
git status -s -uall                                  # staged, unstaged, deleted, and nested untracked files
git log --oneline --name-status "${base}..HEAD" --   # commits created since the recorded base
git diff "$base" HEAD --                             # committed diff since base
git diff --cached                                    # staged diff (includes staged new files)
git diff                                             # unstaged diff
```

- Confirm **zero** files outside the allowed fence were committed, staged, edited, renamed, deleted, or created.
- Read the full text of every untracked (`??`) file listed by `git status -s -uall` separately (staged new files appear in `git diff --cached`, whereas untracked files do not).
- Explicitly acknowledge untracked ignored files (such as an untracked `.env` matched by `.gitignore`, which never appear in `git status` or `git diff`; already-tracked files remain visible even if listed in `.gitignore`) and any evidence that could not be checked.
- Confirm no leftover debug prints, hardcoded secrets, or unrelated formatting edits slipped in, and state clearly what was left untouched.
