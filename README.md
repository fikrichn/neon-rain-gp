# NEON RAIN GP — 3 Laps · 8 Racers · 3 Tracks · 6 Cars · 12 Upgrades

[![make.fun competition](https://make.fun/badge/best-racing-game-20261202-2000.svg)](https://make.fun/c/best-racing-game-20261202-2000)
[![rank](https://make.fun/badge/best-racing-game-20261202-2000/fikrichn/neon-rain-gp/rank.svg)](https://make.fun/c/best-racing-game-20261202-2000)
[![reward](https://make.fun/badge/best-racing-game-20261202-2000/fikrichn/neon-rain-gp/reward.svg)](https://make.fun/c/best-racing-game-20261202-2000)

An original top-down racing game for the [make.fun best racing game bounty](https://make.fun/c/best-racing-game-20261202-2000).

A night-city street racer in the rain. You race 3 laps against 7 AI
rivals on 3 city tracks, driving 1 of 6 cars you can upgrade, through
a 3-race campaign with missions and points between races.

The hook is **drift + slipstream on wet asphalt**: hold SPACE to
drift a corner and charge the boost meter, tuck behind a rival for a
free slipstream speed boost, and spend it with SHIFT — but boosting
builds engine heat, and an overheated engine locks the boost until
it cools. Every track hides one narrow alley shortcut: shorter, but
much slicker and tighter, so taking it is a real gamble.

- **3 tracks:** Pelabuhan (harbor, cyan neon), Pasar Malam (night
  market, pink neon), Jembatan Layang (flyover, violet neon)
- **6 cars** with different grip / acceleration / top speed
- **12 upgrades** in 4 groups (Tires, Engine, Aero, Brakes — 3 levels
  each), bought with points earned from race results
- **Missions per track** (drift distance, overtakes, finishing
  position) pay bonus points; results carry across the campaign

## How to play

- Drive: Arrow keys / WASD — SPACE drift / handbrake — SHIFT boost
- P: pause — M: mute — R: restart race — ENTER: confirm menus
- Open `game/index.html` from any static server and play offline in
  desktop Chrome. Screenshot moments are real renders of the game:
  `game/index.html?shot=race` (mid-race), `?shot=menu`,
  `?shot=upgrade`, `?shot=results`.

## Files

- `game/` — the game itself, a single self-contained `index.html`
  (plain-language outline at the top of the file, no build step, no
  network)
- `screenshots/` — four real renders of the game
- `main.ts` — the hand-in program (Node 22, writes `/output`)
