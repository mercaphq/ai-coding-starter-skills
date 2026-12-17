# AI Coding Starter Skills

Two standalone, tool-agnostic `SKILL.md` guides for scoped AI-assisted coding and diff verification. Drop either folder into `.agents/skills/`, `.claude/skills/`, or your assistant's skills directory.

| Skill | Folder | When to Use |
| --- | --- | --- |
| **Scope Fence & Skip Discipline** | [`scope-fence-and-skip-discipline/SKILL.md`](./scope-fence-and-skip-discipline/SKILL.md) | Starting an AI coding task to define allowed files, reduce drive-by edits, and avoid unnecessary tool or model calls |
| **Proof-First Verification** | [`proof-first-verification/SKILL.md`](./proof-first-verification/SKILL.md) | Implementing fixes (implementation mode) or auditing diffs read-only (review mode) with prove-red-first checks, preserved tests, and evidence handoffs |

## Honest Limits

- **A skill is guidance, not a technical lock.** AI tools can still ignore instructions. Always verify the result with git checks against your recorded base commit, automated tests, and your own diff review before merging or shipping.

---

*Made by MERCAP · https://mercap.io*

## License

Text © 2026 MERCAP, licensed under [CC BY 4.0](./LICENSE). Both skill files (`scope-fence-and-skip-discipline/SKILL.md` and `proof-first-verification/SKILL.md`) and the shell commands in them are also dedicated to the public domain under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/): copy and adapt them into your own projects and agent folders with no credit needed. Provided as is, with no warranty. Read any command before you run it, and commit reviewed work first.
