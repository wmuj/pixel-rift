# PIXEL RIFT — Prototype 1 Playtest Notes

First playable prototype (roadmap item 1: base movement, combat loop, enemy wave spawner).
Single file, no build step, no external assets.

## How to run

Open `index.html` in any modern browser — double-click it, or serve it:

```bash
cd ~/workspace/pixel-rift
python3 -m http.server 8000
# then open http://localhost:8000/index.html
```

No install, no network needed. All sprites are drawn procedurally on canvas;
there are no image or audio downloads.

## Controls

| Action | Keyboard / Mouse | Touch |
|---|---|---|
| Move | WASD or arrow keys | Virtual joystick (left side, appears where you touch) |
| Aim | Mouse position | Faces movement direction |
| Attack | Click or Space (hold to keep swinging) | ATK button (bottom right) |
| Pause | P or Esc | — |
| Restart (after game over) | R or the button | Button |
| Start | Enter or the button | Button |

## What is implemented

- **Top-down arena survival** at 480×270 internal resolution, scaled up with
  `image-rendering: pixelated` for a chunky pixel-art look.
- **Player**: 5 HP hearts, brief invulnerability + knockback after a hit,
  melee sword swing (range 38 px, ~112° arc, 0.38 s cooldown) aimed with the mouse.
- **Enemies ("rift anomalies")**: slimes (slow, tough), shards (fast, fragile,
  from wave 2), brutes (big, high HP, from wave 3). They chase the player,
  deal contact damage, and get slightly faster/tougher each wave.
- **Waves**: wave N spawns 5 + 3N enemies over time, with a "WAVE N" banner.
  Clearing a wave gives a 50 × N score bonus and a 3 s breather before the next.
- **Relics** (14% drop chance on kill, walk over to pick up, last the whole run):
  - **EMBER** — attacks ignite enemies (burn damage over time).
  - **FROST** — all enemies slowed to 65% speed.
  - **VOLT** — each hit chains lightning to the nearest enemy within range.
  Only relics you don't own yet can drop.
- **HUD**: hearts, score, wave, kills, owned relics, next-wave countdown.
- **Juice**: screen shake on hits/kills, hit particles, death bursts, floating
  score text, swing arc flash, enemy hit-flash, invulnerability blink.
- **Flow**: start screen with title + controls → playing → pause (P/Esc) →
  game-over screen with score / wave / kills and restart (R or button).

## Verification (done 2026-12-03)

- `node --check` on the extracted JavaScript: **pass** (3 script blocks, ~25 KB).
- HTML structure parsed: no unclosed/mismatched tags.
- Headless Chromium on this machine could **not** be launched directly —
  the bundled build refuses to start without the platform's WebGL domain
  policy switches, which are only supplied by the sanctioned browser service.
- Instead the real game code was executed in a Node `vm` harness
  (`/tmp/pixel-rift-harness.js`, stubbed DOM/canvas) driving the actual
  `requestAnimationFrame` loop: **18/18 checks passed**, covering start,
  spawning, movement, attack kill, relic pickup, volt chain, pause freeze /
  resume, wave advance after clear, game over, and restart.
- A built-in self-test is also included: open
  `index.html?selftest=1` in a browser and it auto-plays a scripted run and
  writes `SELFTEST OK ...` into a corner readout.

## Known limits

- No sound yet (no audio assets; a WebAudio synth layer is a later step).
- No relic stacking / synergies beyond the three single effects.
- No meta-progression, settings, or save data — one run at a time.
- Enemy AI is pure chase + separation; no ranged attackers or hazards yet.
- Arena is a single fixed room; procedural arena layouts are a later roadmap item.
- Touch aim follows movement direction (no separate aim stick yet).
