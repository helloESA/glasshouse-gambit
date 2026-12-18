# 🌿 Glasshouse Gambit

[![make.fun bounty](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/helloESA/glasshouse-gambit/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/helloESA/glasshouse-gambit/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000)

A bloom-chain card duel in the Great Glasshouse, built for the
[make.fun "Make the best card game" bounty](https://make.fun/bounty/best-card-game-20261218-0000).

Out-bloom five rival gardeners across five wings. Stage cards of one suit in a
row and the **Bloom Chain vine** grows across the trellis — its length
multiplies your attack, with the full math previewed before you commit:
`base × bloom multiplier + counter + season + pollinator`.

## What's inside

- **48 illustrated cards**, 4 suits by colour and shape — Leaf, Rain, Sun, Stone
  (counter cycle Leaf > Stone > Sun > Rain > Leaf)
- **5 rival gardeners**, each with a house rule: Overgrowth, Frost, Thorn
  Mirror, Drought, Deep Roots
- **Regrowth** — deal less than the rival's threshold and she grows back;
  cicil damage is punished, one big combo turn is rewarded
- **Compost** — spent hands feed the next chain instead of vanishing
- **Pollinators** — a honeybee and a glasswing butterfly ride your table
- **Season Dial** — the buffed suit rotates every round, telegraphed
- **Cross-Pollination** — play all four suits in one turn for a Rainbow Bloom
- **Seed boon draft** between wings, **Gardener's Eye** hint search, undo,
  telegraphed rival intent, victory/defeat run statistics with a turning point

All art is original inline SVG drawn by the game's own code; all sound is
synthesized with WebAudio. No libraries, no network requests, no build step.

## Play

Open `game/index.html` in a desktop browser, or serve the folder:

```bash
node serve.ts   # http://localhost:8080
```

Keyboard + mouse: click cards or press 1–5 to stage, `Enter` to commit,
`H` for Gardener's Eye, `U` to unstage.

## Entry program

```bash
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

Copies `game/` + `screenshots/` to the output directory and writes
`dossier.json` via the vendored make.fun library.

## License

MIT — see [LICENSE](LICENSE).
