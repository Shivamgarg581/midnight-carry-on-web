# 🎂 Midnight Carry-On — Web

The public website build of **Midnight Carry-On**, a wobbly 3D party game:
carry the cake, build bridges, clean the mess, unlock doors and deliver to
the VIP table.

- 🌐 Live site: https://meridianx27.tokenized.name
- 🎮 8 party worlds (Deliver Cake, Ready Set, Decorate, Party Night,
  Party House, Rooftop Rush, Gift Party, Bakery Day), 6 levels each
- ⭐ 30-level map, tasks, coins/XP, dress-up customization, daily spin
- ♾️ No task timers, no AI bots — solo play, heavy items ride a trolley
- 💾 Progress (coins, levels, look, tasks) saves in your browser's
  localStorage on this device

## How this repo works

This repo is the **static deploy build** served by GitHub Pages from
`main` / root. `index.html` is a single self-contained file (game code +
styles inlined, ~1 MB) built from the private source repo
`midnight-carry-on`. The `CNAME` file points GitHub Pages at
`meridianx27.tokenized.name`.

To rebuild after a source change, run in the source repo:

```sh
bun ./static/build.mjs
```

which regenerates `index.html` here. Then commit and push — GitHub Pages
redeploys automatically.

## Notes

- Online co-op rooms / leaderboard need a server and are not part of this
  static build; the game says so in its Room panel. Everything else —
  all mains, levels, modes, customization, tasks and rewards — is fully
  playable solo.
- No accounts, no tracking, no data leaves the browser.
