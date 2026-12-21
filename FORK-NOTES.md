# Particles Enhanced – fork notes & Plugin Hub submission

Original plugin: **Particles** by cnnnr (display name "Proven"),
https://github.com/cnnnr/particles — licensed under BSD-2-Clause
(see `LICENSE`, kept unchanged as the licence requires). The original
is already on the Plugin Hub as `plugins/particles`, so this fork
submits under its own name, **Particles Enhanced**.

## What changed in this version (1.3.0)

New **Colour shift** setting (Plugin settings → Particles Enhanced):

- Rotates every particle's colour around the colour wheel, −180° to +180°.
- Applies to all effects at once and updates live (styles rebuild on the
  next client tick after a change).
- Preserves each preset's saturation, brightness, and opacity, so effects
  keep their designed look — only the hue changes.
- Default 0 = original preset colours; behaviour is unchanged unless
  the user moves the slider.

Fork renames done for a separate hub listing:

- Display name → **Particles Enhanced** (`@PluginDescriptor`,
  `runelite-plugin.properties`)
- Config group → `particles-enhanced` (so settings never collide with
  the original plugin)
- Sidebar "suggestions" link → `/plugin-hub/show/particles-enhanced`
- Manifest file name → `particles-enhanced`

## Submitting to the RuneLite Plugin Hub

You cannot submit this as "Particles" — that manifest
(`runelite/plugin-hub` → `plugins/particles`, pointing at
cnnnr/particles) is taken. The steps below submit it as a separate
plugin. (RuneLite instead recommends contributing to the existing
plugin to avoid fragmentation — but a separate listing is allowed.)

1. **Publish your repo.** Create a public GitHub repo (e.g.
   `particles-enhanced`), put this folder's contents in it, and push to
   its default branch. The hub builds from a committed hash, so the
   content must be committed, not just local.

2. **Test it first.** Run `./gradlew run`, log in with your Jagex
   account, and check the Colour shift slider actually recolours
   particles in-game. Automated tests (18, all passing) cover the
   colour math, not the rendered result.

3. **Set the author.** Replace `author=Proven` in
   `runelite-plugin.properties` with your GitHub username (it is still
   Proven's — left unchanged so you can credit the original author in
   the README/description, which already do). Commit and push.

4. **Fork plugin-hub.** Fork https://github.com/runelite/plugin-hub,
   create a branch, and add ONE file: `plugins/particles-enhanced`
   (no extension — a template is in `plugin-hub-manifest/` here):

   ```
   repository=https://github.com/YOUR-USERNAME/particles-enhanced.git
   commit=<full 40-character hash of your latest commit>
   ```

   Get the hash from your repo's Commits page (click the commit, copy
   the full hash) or `git rev-parse HEAD`.

5. **Open the PR.** From your fork/branch, open a pull request
   against `runelite/plugin-hub` with a short description of the
   plugin. PR CI builds the plugin — a green ✔️ means it compiles
   against the current RuneLite client.

6. **Wait for review.** Maintainers check it isn't malicious, doesn't
   break Jagex's third-party guidelines, and isn't a rejected
   feature. If CI or review requests changes, fix, push a new commit,
   and update `commit=` in the manifest on the same PR.

7. **Updates later.** Push code to your repo, then open a PR against
   plugin-hub updating only the `commit=` line in
   `plugins/particles-enhanced`.
