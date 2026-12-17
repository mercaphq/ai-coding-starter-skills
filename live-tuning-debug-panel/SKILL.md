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

- Put the panel in **one dedicated dev helper file**, mounted from one place, and name both paths as the allowed files before creating them. Gate the mount behind a build-time development flag so production builds leave the panel out; a runtime debug toggle alone still ships the panel's code.
- Expose only the **3–8 parameters** currently being tuned (sliders, numeric inputs, toggles) wired directly to live state so changes take effect immediately without rebuilding.
- Include two mandatory buttons:
  - **Reset to Baseline** (restores the starting constants immediately)
  - **Copy / Export Values** (prints or copies the current numbers as JSON or ready-to-paste constants so tuned settings are never lost)

## 2. Clamp Safety & Comfort Bounds

Always enforce sensible min/max limits on live controls:
- **Audio:** cap gain at unity (1.0, no boost) unless the user asks for more, and prevent runaway stacking when effects retrigger rapidly. The panel can't know how loud the listener's speakers or headphones are.
- **Flicker / motion:** never allow more than three flashes in any one-second period, keep transitions away from harsh strobing, and respect reduced-motion settings where applicable.
- **Physics / layout:** prevent zero, negative, or `NaN` values that freeze or crash the scene or page.

## 3. Bake Confirmed Constants, Then Gate or Strip

1. Let the user tune live and reply with their chosen numbers (for example, `"bake 0.33 ambient light and 0.10 basement light"`).
2. Write those exact confirmed values into the real application defaults or config.
3. Ask the user whether to **keep the dev panel gated** behind the dev flag for future tuning or **remove the dev helper file and its mount** completely.

## 4. Verify With the Panel Off

Before calling the task done:
- Run the build or relevant check with the dev tuning panel **disabled** (production mode) so the baked constants work on their own, and confirm the production output does not contain the panel (for example, search the built files for the panel's name).
- Report the base commit SHA, tested working-tree state, exact constants baked, files touched, and anything that could not be verified live.
