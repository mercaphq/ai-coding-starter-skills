---
name: scope-fence-and-skip-discipline
description: >-
  Use before starting an AI-assisted coding, editing, or refactoring task to
  define allowed file paths, reduce drive-by edits, and avoid unnecessary tool
  or model calls.
---

# Scope Fence & Skip Discipline

Use this skill at the start of a coding or editing task to keep AI changes minimal, auditable, and reversible.

**Prerequisite:** Start from a committed working version in git (`git status -s -uall` clean). Confirm sensitive files (such as `.env`) are **not tracked** (`git ls-files .env` empty) as well as listed in `.gitignore` — adding an already-tracked file to `.gitignore` does not untrack or protect it. Stage reviewed baseline files individually (`git add path/to/file`), inspect `git diff --cached`, and commit as separate steps (stopping if staging fails), then record the verified starting commit SHA (stop if `git rev-parse` fails, and retain that SHA across fresh sessions):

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
- If an unwanted uncommitted attempt needs parking (after user approval, remembering Git shares `refs/stash` across worktrees): clear `$saved` / `saved` first, distinguish a missing `refs/stash` (`git show-ref --exists refs/stash` exiting `2` inside a valid repo with `HEAD`) from a lookup error (require a resolved `stash@{0}` on exit `0`, accept absence only on exit `2`, and abort on any other exit), tag this attempt with a unique marker (`$mark` / `mark`), run `git stash push --include-untracked -m "$mark"` and verify exit `0`, capture `$candidate` / `candidate` (`git rev-parse --verify -q 'stash@{0}'`) and its subject (`git show -s --format=%s "$candidate"`), and assign `$saved` / `saved` **only inside the verified success branch** when lookup succeeded, push exited `0`, `$candidate` is nonempty and differs from `$before`, and the subject ends with `": $mark"` (otherwise leave `$saved` unset and report an error). Keep restore as a single guarded statement (`if ($saved) { git stash apply "$saved" } else { Write-Error "Assign saved stash SHA first." }` in PowerShell; `if [ -n "$saved" ]; then git stash apply "$saved"; else echo "Assign saved stash SHA first." >&2; false; fi` in Bash); avoid bare `git stash pop`. Remind the user that `git stash` does **not** save untracked ignored files or commits already made.

## 3. Keep Moves and Behavior Changes Separate

- Never mix a file move or formatting cleanup with a bug fix or feature in the same commit.
- A move-only commit should preserve identical behavior and pass the exact same checks before and after.

## 4. Mandatory Git Audit Before Handoff

A prompt is a request, not a lock. Restore your recorded `$base` / `base` SHA in your shell and **validate it as a nonempty commit SHA** before inspecting **all five change surfaces** separately (an unset base silently omits committed changes in `git log ..HEAD`):

```powershell
# PowerShell — validate $base before auditing all 5 surfaces
if (-not $base) { Write-Error 'Set $base to your recorded commit SHA first.' } else { $baseOk = git rev-parse --verify -q ($base + '^{commit}'); if ($LASTEXITCODE -ne 0 -or -not $baseOk) { Write-Error 'Invalid $base commit SHA; stop and inspect.' } else { git status -s -uall; git log --oneline --name-status ($baseOk + '..HEAD') --; git diff $baseOk HEAD --; git diff --cached; git diff } }
```

```bash
# Bash — validate base before auditing all 5 surfaces
if [ -z "$base" ] || ! base_ok=$(git rev-parse --verify -q "${base}^{commit}") || [ -z "$base_ok" ]; then
  echo "Set base to a valid recorded commit SHA first." >&2; false
else
  git status -s -uall
  git log --oneline --name-status "${base_ok}..HEAD" --
  git diff "$base_ok" HEAD --
  git diff --cached
  git diff
fi
```

- Confirm **zero** files outside the allowed fence were committed, staged, edited, renamed, deleted, or created.
- Read the full text of every untracked (`??`) file listed by `git status -s -uall` separately (staged new files appear in `git diff --cached`, whereas untracked files do not).
- Explicitly acknowledge untracked ignored files (such as an untracked `.env` matched by `.gitignore`, which never appear in `git status` or `git diff`; already-tracked files remain visible even if listed in `.gitignore`) and any evidence that could not be checked.
- Confirm no leftover debug prints, hardcoded secrets, or unrelated formatting edits slipped in, and state clearly what was left untouched.
