# Twin Tides — Living Spot-the-Difference Journey

[![make.fun bounty](https://make.fun/badge/best-spot-the-difference-game-20261215-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400)
[![rank](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/elvasco7/twin-tides-spot-the-difference/rank.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400)
[![reward](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/elvasco7/twin-tides-spot-the-difference/reward.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400)

A complete, original spot-the-difference game that plays offline in a desktop
browser from its own static files. Entry for the make.fun bounty
"Make the best spot the difference game".

## Play

Open `game/index.html` in a desktop browser, or serve the folder:

```sh
node serve.ts   # then open http://localhost:8080
```

Five hand-drawn **living scenes** (Harbor Dawn, Night Market, Alpine Cabin,
Night Station, Sunset Park) linked as one story journey on a visible journey
map, each with 7–8 differences. The scenes move — gulls flap, water flows,
bulbs twinkle, snow falls, train steam rises, leaves drift — and each level
has a **living difference** that only reveals itself in motion (a flickering
bulb, a backwards-sweeping clock hand, a pulsing sparkle). Every frame is a
pure function of time (`drawLiving(ctx, level, variant, t)`), and a **daily
seed** (`TIDE-YYYYMMDD`) deterministically sets flock and particle paths so
all players see the same living scene each day. Magnifier zoom, three
difficulty modes, and a final title screen round it out. Click a difference on either
picture, or play by keyboard: arrow keys move the ring, Tab switches
picture, Enter marks, H asks for a hint, R restarts. Found differences get
gold markers on both pictures, a counter shows how many remain, and there is
a score, a timer, miss penalties, hints and synthesised WebAudio sounds.
No network requests, no external assets — every picture is drawn with canvas
code in `game/index.html`.

## Hand in

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

`main.ts` (Node 22, standard library only) copies `game/` and `screenshots/`
to the output directory and writes `dossier.json` with the vendored
make.fun library in `vendor/makefun-game.ts` (copied unchanged from the
bounty kit).

## License

MIT — see `LICENSE`.
