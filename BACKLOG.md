# Pebble Rain: backlog

Updated 2026-12-15 for the 0.3.0 release. BC decides the order.

## Done

- The name, the brief and the look and sound picks (2026-12-13).
- The game folder from the twin-stick starter. Day one check passes.
- 0.1.0 The Lotus Pond, released 2026-12-13. Five boards, the whole core loop, the look and the sound, built in three pieces (`P1_BRIEF.md`, `P2_BRIEF.md`, `P3_BRIEF.md`) plus the fresh review fixes (`R1_REVIEW_FIXES.md`).
- 0.2.0 Bamboo Grove, released 2026-12-15 at 2:54 AM Central. Five grove boards with bamboo gates that swing when hit, the golden hour backdrop, two grove achievements and save version 2. Built in three pieces (`P4_BRIEF.md`, `P5_BRIEF.md`, `P6_BRIEF.md`) plus the review tests (`R2_REVIEW_FIXES.md`).
- 0.3.0 Moon Garden, released 2026-12-15 at 11:06 AM Central. Five night boards with moon stones that light at the first touch and sink at the next, the full moon backdrop, a silver finale, the glow chime, two garden achievements and save version 3. Built in three pieces (`P7_BRIEF.md`, `P8_BRIEF.md`, `P9_BRIEF.md`) plus the review fixes (`R3_REVIEW_FIXES.md`).

## Now

- Nothing in progress. BC picks the next release from the lists below.

## Small fixes found in the 0.1.0 review (not built yet)

- Hover and focus are both gold in the menus, so with a mouse two buttons can look picked at once.
- The HUD's Best line jumps to the new best as the bonus begins, before the score counts up to it.
- In portrait the board is small with a lot of water below it.
- Every headless run ends with "ObjectDB instances leaked" at exit.

## Small things found while building 0.2.0 (not built yet)

- Gates swing up when opened. A pebble that lands on a shut gate can be lifted by it and flip it up to 4 times in one drop (The Fence, Grove Bloom). A short settle time before a gate can flip again would calm it.
- No gate may sit under the spout's straight drop line (it caused an endless bounce at the starting aim, fixed before release). So Hidden Pond and Grove Bloom have their middle pocket left of centre.
- In portrait the spout ends in mid-sky on both areas.

## Notes from the 0.2.0 review (not built yet)

- The spout line rule (no gate sweep within 40 px of x 800) lives only in `tools/make_boards.py`. `scripts/board_data.gd` does not check it, so a hand-edited board file could bring the endless bounce back.
- When the pebble centre lands exactly on a gate pole, the push-out side is arbitrary. It could rarely push a pebble through. No test has hit it.
- Clearing a grove board also earns Pond Cleared. The text says "Clear a board", so only the name is odd.
- Nothing tests touch-drag scrolling of the Boards list in portrait.
- The guide test sets a gate half-swung at aim time, but the swing always ends before the pebble arrives, so no case meets a gate already swinging at the drop. Cases where the pebble meets a gate it just flipped all match.

## Small things found while building 0.3.0 (not built yet)

- On grove and garden boards one or two pieces sit under the top left HUD text (Buds left). They still read, but the text covers part of them. The board maker could keep that corner clear.
- The Boards list shows two columns at 16:9 and 4:3 (the lock text is too wide for three). A wider screen may get three. Nobody has seen it on a real wide screen yet.
- The moon stone's sinking look (a second ring and a pulse) is subtler on a long stone than on a round one.

## Asked for by BC, not built yet

## Ideas to choose from (BC picks by number)

1. Moon Garden: night boards where stones glow only after a pebble touches them. Released in 0.3.0.
2. Waterfall Steps: tall boards with a current that pushes the pebble sideways.
3. Koi Pool: a slow koi swims under the stones. A pebble that lands on its back rides it a little way, like the lily pad but in the middle of the board.
4. Daily Pond: one fresh board each day, made from the date, with its own best score.

## Later

- Google Play. Not planned for now.

## Not planned (they break the pillars)

- Roguelike runs, relics and build combos (BRIEF.md, out of scope).
- Online scores and leaderboards (G4.4).

## Decisions from BC

- 2026-12-13: a classic peg game with no twist (N66).
- 2026-12-13: the name Pebble Rain.
- 2026-12-13: the brief approved, with a wide 16:9 board and the split pebble as the gold stone's power.
- 2026-12-13: title font DynaPuff and the Recommended picks for the rest of the look and sound page. Later the same day his full picks changed one: the River pebble instead of the Moonstone.
- 2026-12-13: "Start Bamboo Grove". Taken as his yes that the first area feels right (G4.13). The grove is 0.2.0.
- 2026-12-13: the Bamboo Grove picks, all Recommended: gates swing when hit, the golden hour backdrop, the single pole gate, Kalimba Relaxation Music and the grove opens after Full Bloom.
- 2026-12-14: "Release 0.2.0".
- 2026-12-15: "1 Moon Garden". The third area is 0.3.0.
- 2026-12-15: the Moon Garden picks, all Recommended: light, then sink, the full moon garden backdrop, silver moonlight, Kalimba Relaxation Music and the garden opens after Grove Bloom.
