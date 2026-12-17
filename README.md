# AI Coding Starter Skills

Two drop-in `SKILL.md` files that keep AI coding assistants inside the files you name and prove fixes actually ran before calling them done.

## Why These Are Free

Most AI coding mistakes happen for the same two reasons: touching files you never asked to touch, and claiming *"Fixed!"* without running a check. We're sharing our two core starter skills free so anyone can drop them into any agent workflow right away — no install, no account, no lock-in.

## How to Use

1. Copy either (or both) skill folders into your assistant's skills directory (`.agents/skills/`, `.claude/skills/`, etc.).
2. Start coding tasks with **`scope-fence-and-skip-discipline`** to lock allowed files and avoid wasted tool calls.
3. Run bug fixes or read-only diff audits with **`proof-first-verification`** to require real failing-then-passing output and preserved tests.

## What's Included

| Skill | File | What It Does |
| --- | --- | --- |
| **Scope Fence & Skip Discipline** | [`scope-fence-and-skip-discipline/SKILL.md`](./scope-fence-and-skip-discipline/SKILL.md) | Locks allowed file paths, blocks unapproved git mutations, and audits all 5 git change surfaces before handoff. |
| **Proof-First Verification** | [`proof-first-verification/SKILL.md`](./proof-first-verification/SKILL.md) | Separates implementation mode vs. read-only review mode, requires prove-red-first checks, and enforces blind review handoffs. |

## Honest Limits

- **A skill is guidance, not a lock.** AI tools can still ignore instructions — verify every change with git checks against your recorded base commit and your own tests before merging.

---

*Made by MERCAP · https://mercap.io*

## License

Text © 2026 MERCAP, licensed under [CC BY 4.0](./LICENSE). Both skill files (`scope-fence-and-skip-discipline/SKILL.md` and `proof-first-verification/SKILL.md`) and the shell commands in them are also dedicated to the public domain under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/): copy and adapt them anywhere, no credit needed. Provided as is, with no warranty. Read any command before you run it, and commit reviewed work first.
