# AI Coding Starter Skills

Four drop-in `SKILL.md` files that help keep AI coding assistants inside the files you name, catch dictation typos before they derail builds, replace blind tweak loops with live sliders, and ask for proof that fixes ran before calling them done.

## Why These Are Free

Four avoidable traps burn a lot of AI coding time: touching files you never asked to touch, claiming *"Fixed!"* without running a check, executing mangled voice-to-text rambles literally, and repeating 15 slow rebuild prompts to nudge a visual or audio setting by 10%. We're sharing these four starter skills free so anyone can drop them into any agent workflow right away — no install, no account, no lock-in.

## How to Use

1. Copy any (or all) skill folders into your assistant's skills directory (`.agents/skills/`, `.claude/skills/`, etc.).
2. Start coding tasks with **`scope-fence-and-skip-discipline`** to lock allowed files and avoid wasted tool calls.
3. Run bug fixes or read-only diff audits with **`proof-first-verification`** to require real failing-then-passing output and preserved tests.
4. Keep **`voice-prompt-sanitizer`** enabled if you dictate prompts or dump multi-feature brain waves, and **`live-tuning-debug-panel`** whenever you're dialing in UI, motion, audio, lighting, or game feel.

## What's Included

| Skill | File | What It Does |
| --- | --- | --- |
| **Scope Fence & Skip Discipline** | [`scope-fence-and-skip-discipline/SKILL.md`](./scope-fence-and-skip-discipline/SKILL.md) | Locks allowed file paths, blocks unapproved git mutations, and audits all 5 git change surfaces before handoff. |
| **Proof-First Verification** | [`proof-first-verification/SKILL.md`](./proof-first-verification/SKILL.md) | Separates implementation mode vs. read-only review mode, requires prove-red-first checks, and enforces blind review handoffs. |
| **Voice Prompt Sanitizer** | [`voice-prompt-sanitizer/SKILL.md`](./voice-prompt-sanitizer/SKILL.md) | Catches speech-to-text homophones, strips mid-sentence retractions, splits sprawling rambles, and pauses for 1-word confirmation before editing. |
| **Live-Tuning Debug Panel** | [`live-tuning-debug-panel/SKILL.md`](./live-tuning-debug-panel/SKILL.md) | Builds an isolated dev-only slider overlay with safe bounds and value export so you dial exact feel values live, then bakes them into defaults. |

## Honest Limits

- **A skill is guidance, not a lock.** AI tools can still ignore instructions — verify every change with git checks against your recorded base commit and your own tests before merging.

---

*Made by MERCAP · https://mercap.io*

## License

Text © 2026 MERCAP, licensed under [CC BY 4.0](./LICENSE). All four skill files (`scope-fence-and-skip-discipline/SKILL.md`, `proof-first-verification/SKILL.md`, `voice-prompt-sanitizer/SKILL.md`, and `live-tuning-debug-panel/SKILL.md`) and the shell commands in them are also dedicated to the public domain under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/): copy and adapt them anywhere, no credit needed. Provided as is, with no warranty. Read any command before you run it, and commit reviewed work first.
