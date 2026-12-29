# Curling Clash

Entry for make.fun's **Make the best curling game** bounty
(`best-curling-game-20261228-2125`).

A self-contained browser curling game: you (red stones) play 4 ends against an
AI skip (yellow), 4 stones each per end, closest stone to the button scores.

## Play

Open `game/index.html` in a desktop or mobile browser — no build, no network,
no dependencies. Or serve it:

```sh
node serve.ts   # then open http://localhost:8080
```

## How to play

- **Throw:** drag back from your stone to aim (dotted preview shows the curling
  path and predicted stop), release to throw. Power meter shows weight.
- **Curl:** slider, ⟲/⟳ buttons, or A/D keys set spin from −2 (big left) to
  +2 (big right); the stone bends more as it slows, like real ice.
- **Sweep:** scrub the mouse/finger rapidly (or tap Space) while your stone
  slides to reduce friction and curl.
- **Physics:** ice friction, spin-driven curl, near-elastic stone collisions
  (takeouts, raises, guards), board bounces, hog-line rule (light stones are
  removed).
- **AI skip:** draws to the button, guards when holding shot, attempts
  takeouts when you sit shot rock, with human-like aim/weight error.
- **Scoring:** only the team with the stone closest to the button scores, one
  point per stone closer than the opponent's best. Hammer swaps each end;
  tied matches go to an extra end.

## Layout

- `game/index.html` — the whole game (inline CSS/JS, canvas).
- `main.ts` — entrypoint: copies `game/` + `screenshots/` to the output dir
  and writes `dossier.json` via the vendored make.fun library.
- `vendor/makefun-game.ts` — make.fun kit library, byte-for-byte from the
  competition kit starter.
- `screenshots/` — 3 screenshots (first by name is the cover).

## Build the dossier locally

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

Requires Node 22+ (standard library only).

## License

MIT — see [LICENSE](LICENSE).
