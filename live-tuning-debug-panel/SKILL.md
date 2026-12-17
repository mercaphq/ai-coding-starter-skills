---
name: live-tuning-debug-panel
description: >-
  Use when iterating on subjective visual, lighting, animation, layout, audio,
  or physics feel parameters so the user can dial exact values in a dev-only
  overlay instead of running repeated blind rebuild prompts.
---

# Live-Tuning Debug Panel

Use this skill whenever a task shifts from building functionality to dialing in subjective "feel" (lighting intensity, animation speed, spacing, audio levels, flicker timing, camera speed, or physics friction).

## 0. When to Trigger (and When to Skip)

- **Trigger when** the user asks for relative or subjective feel adjustments (`"make it darker"`, `"slower fade"`, `"less bounce"`, `"tighter spacing"`, `"buzzing is too loud"`) — especially after one or two back-and-forth tweaks.
- **Skip** for one-off exact specs (`"set padding to 16px"`) or non-interactive backend and CLI tasks.

## 1. Build an Isolated Dev-Only Tuning Panel First

- Put the panel in **one dedicated dev helper file**, mounted from one place, with confirmed values later baked into one explicit defaults/config file. Name **all three paths** (helper, mount, and defaults/config file) and obtain explicit user authorization as the allowed files before creating or editing any of them. Gate the mount behind a build-time development flag so production builds leave the panel out; a runtime debug toggle alone still ships the panel's code.
- Expose only the **3–8 parameters** currently being tuned (sliders, numeric inputs, toggles) wired directly to live state so changes take effect immediately without rebuilding.
- Include two mandatory buttons:
  - **Reset to Baseline** (restores the starting constants immediately)
  - **Copy / Export Values** (prints or copies the current numbers as JSON or ready-to-paste constants so tuned settings are never lost)

## 2. Clamp Safety & Comfort Bounds

Always enforce sensible min/max limits on live controls:
- **Audio:** cap gain at unity (1.0, no boost) unless the user asks for more, and prevent runaway stacking when effects retrigger rapidly. The panel can't know how loud the listener's speakers or headphones are.
- **Flicker / motion:** never allow more than three flashes in any one-second period, keep transitions away from harsh strobing, and respect reduced-motion settings where applicable.
- **Physics / layout:** prevent zero, negative, or `NaN` values that freeze or crash the scene or page.

## 3. Re-Validate Confirmed Constants, Then Bake & Gate or Strip

1. Let the user tune live and reply with their chosen numbers (for example, `"bake 0.33 ambient light and 0.10 basement light"`).
2. **Validate every confirmed value again against §2 before baking.** **Reject** invalid, non-finite, or crash-prone numbers (`NaN`, zero/negative sizes) and **hard safety-limit violations** (more than three flashes in any one-second period) — do not bake them even if requested. Permit an explicit user override **only** for adjustable comfort preferences (such as audio gain above unity `1.0` when the user explicitly requests it, while keeping runaway stacking prevented).
3. Write only the validated confirmed values into the authorized defaults/config file.
4. Ask the user whether to **keep the dev panel gated** behind the build-time dev flag for future tuning or **remove the dev helper file and its mount** completely.

## 4. Verify Production Exclusion & Baked Defaults

Before calling the task done:
- Run the build or relevant check with the dev tuning panel **disabled** (production mode) so the baked constants work on their own.
- Verify that production builds exclude the dev helper **through the build graph** (for example, inspecting the bundler module graph, build manifest/stats, or conditional import graph) rather than relying solely on a plain panel-name text search, which minification or identifier mangling can defeat. If the toolchain cannot inspect the build graph, mark production exclusion as `UNVERIFIED` instead of claiming it passed.
- Report the base commit SHA, tested working-tree state, exact constants baked, files touched, and anything that could not be verified live.
