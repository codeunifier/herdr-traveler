# Traveler

A layout for the [Herdr](https://herdr.dev) desktop app: a pixel-art village at dusk on the left, a parchment map behind your terminals, and every agent drawn as a traveler with HP (context left) and SP (five-hour quota left) bars.

![Traveler](preview.png)

- **Agents are travelers.** A tab's name picks its job: warrior, scholar, dancer, hunter, cleric, apothecary, thief or merchant (`mods/traveler-agents/jobs.json` pins names to jobs; everything else is assigned by name). Working travelers swing and cast, blocked ones raise a hand, idle ones breathe.
- **Spaces are inns.** Each space gets a palace, mansion, church or colosseum, and under its name only what is unusual about its git: uncommitted files, unpushed commits, repos without a remote, a branch other than master or main.
- **Tabs carry portraits**, and the tab bar holds the Files, Changes and Inbox panel buttons; the panel choice is remembered per space.
- **Inbox** lists images, videos and PDFs dropped into `~/.config/herdr-app/data/inbox/files` and opens them with the system viewer.
- **Theme `traveler-dusk`**: navy, parchment text, gold accent, orange cursor.

## Install

Ask your agent to add `github.com/codeunifier/herdr-traveler` (Herdr's `AGENTS.md` tells it how), or by hand:

```sh
git clone https://github.com/codeunifier/herdr-traveler
cd herdr-traveler
cp -r layouts/traveler.json layouts/traveler.png ~/.config/herdr-app/layouts/
cp themes/traveler-dusk.json ~/.config/herdr-app/themes/
cp -r mods/traveler-agents mods/traveler-chrome mods/traveler-spaces mods/traveler-tabs mods/inbox ~/.config/herdr-app/mods/
mkdir -p ~/.config/herdr-app/data/traveler && cp data/traveler/statusline.mjs ~/.config/herdr-app/data/traveler/
herdr-app do layout.switch '{"name":"traveler"}'
```

Copy real files, not symlinks: Herdr loads images and reloads mods only from inside its home. `ctrl-shift-l` switches layouts.

### HP and SP bars (Claude Code)

The bars read a small cache that a Claude Code statusline writes. Add this to `~/.claude/settings.json`:

```json
"statusLine": {
  "type": "command",
  "command": "node ~/.config/herdr-app/data/traveler/statusline.mjs",
  "refreshInterval": 60
}
```

The script prints nothing, reads no credentials, and only runs inside Herdr terminals (it needs `HC_TERMINAL_ID`). It replaces any statusline you already use. Without it the bars read "—".

## What it reads and runs

- `git status`, `git rev-parse` on the folders your spaces' terminals are in, and `hc machine ls`, as Herdr's own spaces list does.
- `find`, `stat` and `xdg-open` for the Inbox folder (Linux commands; see `RECIPE.md` for macOS).
- The statusline cache in `~/.config/herdr-app/data/traveler/sessions/`.
- No network.

`RECIPE.md` is the full brief, for anyone (or any agent) rebuilding it from scratch.
