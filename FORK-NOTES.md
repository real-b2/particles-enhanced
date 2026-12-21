# Particles Enhanced – fork notes

Original plugin: **Particles** by cnnnr (display name "Proven"),
https://github.com/cnnnr/particles — licensed under BSD-2-Clause
(see `LICENSE`, kept unchanged as the licence requires). The original
is on the Plugin Hub as `plugins/particles`, so this fork submits
under its own name, **Particles Enhanced**.

## What changed in this version (1.3.0)

**Per-item colour customisation.** Every sidebar row gets a colour
swatch showing that effect's current particle colour:

- Left-click opens **RuneLite's own colour picker** (the same dialog
  other plugins use for colour settings) and recolours just that
  effect — a folder row recolours every member of the folder.
- Right-click resets to the preset colour.
- Preset opacity is kept, and colour-over-life fades stay coherent:
  the fade's end colour rotates by the same hue delta, so fire still
  "cools" the same way, just in your colour.
- Overrides persist in their own config key alongside enable
  toggles, applied over the bundled presets on load. Developer mode
  is unaffected.

Fork renames for a separate hub listing:

- Display name → **Particles Enhanced** (`@PluginDescriptor`,
  `runelite-plugin.properties`)
- Config group → `particles-enhanced` (settings never collide with
  the original plugin)
- Sidebar "suggestions" link → `/plugin-hub/show/particles-enhanced`

## Guidelines compliance

Checked against the RuneLite plugin rules (see `AGENTS.md`):

- Cosmetic only — no information advantage, no server interaction,
  no menu/input/interface changes
- No reflection, JNI/JNA, Unsafe, or external processes
- No new dependencies; Java 11 (`options.release.set(11)`),
  `build=standard`
- No `Thread.sleep`, no blocking IO added on the client thread;
  logging is debug-level only
- BSD-2-Clause licence retained; original author credited in README,
  plugin description, and the hub PR

## Submission status

- Repo: https://github.com/real-b2/particles-enhanced
- Hub PR: https://github.com/runelite/plugin-hub/pull/22816
  (manifest `plugins/particles-enhanced` → latest commit; CI build
  passed, awaiting maintainer review)

After merge, updates are: push code here, then open a PR against
runelite/plugin-hub updating only the `commit=` line in
`plugins/particles-enhanced`.
