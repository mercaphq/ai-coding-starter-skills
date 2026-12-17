---
name: voice-prompt-sanitizer
description: >-
  Use when a prompt appears voice-dictated, stream-of-consciousness, or mixes
  multiple unrelated requests, mid-sentence self-corrections, or likely
  speech-to-text typos, to confirm a clean plan before editing files or
  spawning subagents.
---

# Voice Prompt Sanitizer & Intent Gate

Use this skill when a user dictates prompts out loud or drops a rapid multi-feature ramble so the assistant does not burn tokens or edit files based on mangled speech-to-text words or cancelled ideas.

## 0. When to Trigger (and When to Skip)

- **Trigger when** the prompt contains likely speech-to-text homophones or out-of-context words next to developer terms (for example, `swap` near `swarm`, `get` near `git`, `solve` near `stall`, `ball` vs. `bowl`, or a sudden unrelated noun), mid-sentence retractions (`"never mind"`, `"scratch that"`, `"sorry, CRT not VHS"`, `"don't listen to me"`), or 4+ loosely connected feature requests in one message.
- **Skip** on short, clear, unambiguous typed requests so clean work moves without extra back-and-forth.

## 1. Pause Before Acting

- Make **zero** file edits, run **zero** Git state-changing commands, and spawn **zero** subagents until the user confirms the cleaned plan.

## 2. Strip Retractions & Flag Dictation Traps

- Remove instructions the user explicitly cancelled or overrode later in the same message, and note briefly what was dropped so nothing silently survives.
- Quote any suspicious homophone or stray word verbatim alongside your best technical interpretation (for example: `"swap all that"` → did you mean **run in parallel / swarm**, or literally swap two items?).
- Mark genuinely ambiguous items as `NEEDS CLARIFICATION` instead of guessing or building a literal interpretation of an obvious dictation typo.

## 3. Split Sprawling Dumps Into an Ordered Checklist

- Break multi-feature brain dumps into a short numbered list (**one sentence per item**).
- Note the target area or file scope for each item and flag any direct conflicts between items (for example, changing and removing the same UI element) as `CONFLICT — NEEDS DECISION`.
- Put small, reversible fixes ahead of broad visual or architectural overhauls.

## 4. One-Word Confirmation Gate & Preserved Approvals

Keep the confirmation block under 15 lines:

```text
Cleaned plan (nothing edited yet):
1. <first clear task> — <target area>
2. <second clear task> — <target area>

Dropped retractions: <cancelled item(s), or "none">
Dictation checks / conflicts: <"heard X -> assuming Y?" / "CONFLICT", or "none">

Reply "go" to run #1, "go all" to run resolved non-conflicting items in order, or correct any line.
```

- **`go all` boundary:** Never execute cancelled retractions, items marked `NEEDS CLARIFICATION`, or unresolved `CONFLICT` items even when the user replies `go all` — run only the clean, resolved, non-conflicting items and stop to ask on the held ones.
- **Separate approvals still apply:** Confirming intent with `go` or `go all` does **not** grant blanket approval for Git state-changing commands (`reset`, `checkout`, `restore`, `clean`, `stash`, `add`, `commit`, `push`, `merge`, or `rebase`), package installs, deploys, or database changes — still ask explicitly before running any of those, and follow normal file-fence and verification rules.
