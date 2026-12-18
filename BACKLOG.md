# Pebble Rain: backlog

Updated 2026-12-17 for the 0.5.0 release. BC decides the order.

## Done

- The name, the brief and the look and sound picks (2026-12-13).
- The game folder from the twin-stick starter. Day one check passes.
- 0.1.0 The Lotus Pond, released 2026-12-13. Five boards, the whole core loop, the look and the sound, built in three pieces (`P1_BRIEF.md`, `P2_BRIEF.md`, `P3_BRIEF.md`) plus the fresh review fixes (`R1_REVIEW_FIXES.md`).
- 0.2.0 Bamboo Grove, released 2026-12-15 at 2:54 AM Central. Five grove boards with bamboo gates that swing when hit, the golden hour backdrop, two grove achievements and save version 2. Built in three pieces (`P4_BRIEF.md`, `P5_BRIEF.md`, `P6_BRIEF.md`) plus the review tests (`R2_REVIEW_FIXES.md`).
- 0.3.0 Moon Garden, released 2026-12-15 at 11:06 AM Central. Five night boards with moon stones that light at the first touch and sink at the next, the full moon backdrop, a silver finale, the glow chime, two garden achievements and save version 3. Built in three pieces (`P7_BRIEF.md`, `P8_BRIEF.md`, `P9_BRIEF.md`) plus the review fixes (`R3_REVIEW_FIXES.md`).
- 0.3.1 small fixes, released 2026-12-16 at 8:53 AM Central. Calmer gates (a 0.6 second rest after each swing), a clear top left corner on 8 boards, a clearer sinking ring on long moon stones, a bamboo pipe and a one time turn sideways hint in portrait, menu hover that differs from focus and Pond Cleared for pond boards only. Kit 1.31.0. Built in two pieces (`F1_BRIEF.md`, `F2_BRIEF.md`) plus the review fixes (`R4_REVIEW_FIXES.md`).
- 0.4.0 Waterfall Steps, released 2026-12-16 at 2:05 PM Central. Five morning boards with swirling eddies that curve the pebble round them (strength 10000, water drag 9), the morning falls backdrop, flowing ribbon eddies with still arrows under Reduce motion, a peach finale, the eddy swirl sound, two achievements and the area after Midnight Bloom. Save version stays 3. Kit 1.32.0. Built in three pieces (`P10_BRIEF.md`, `P11_BRIEF.md`, `P12_BRIEF.md`) plus a drag follow-up on P10. Plan: `WATERFALL_PLAN.md`.
- 0.5.0 Tall boards, released 2026-12-17 at 6:11 PM Central. Every board has a second, tall layout on a 1000 x 1600 board, shown about 1.6 times bigger on an upright phone. The game picks the layout that shows the board bigger and swaps between drops, keeping every bloom. Four tall paintings, soft clouds at the top upright so the bamboo spout shows only a short stub (BC's ask), and the "Turn sideways" hint is gone. Save version stays 3. Kit 1.32.0. Built in five pieces (`P13_BRIEF.md` to `P17_BRIEF.md`) plus the review fixes (`R5_REVIEW_FIXES.md`, `R6_REVIEW_FIXES.md`). Plan: `TALL_PLAN.md`.

## Now

- Nothing in progress. Next is BC's pick from the ideas below, the notes or the kit Credits screen.

## Small fixes found in the 0.1.0 review (not built yet)

- The HUD's Best line jumps to the new best as the bonus begins, before the score counts up to it.
- Every headless run ends with "ObjectDB instances leaked" at exit.

## Small things found while building 0.2.0 (not built yet)

- No gate may sit under the spout's straight drop line (it caused an endless bounce at the starting aim, fixed before release). So Hidden Pond and Grove Bloom have their middle pocket left of centre.

## Notes from the 0.2.0 review (not built yet)

- The spout line rule (no gate sweep within 40 px of x 800) lives only in `tools/make_boards.py`. `scripts/board_data.gd` does not check it, so a hand-edited board file could bring the endless bounce back.
- When the pebble centre lands exactly on a gate pole, the push-out side is arbitrary. It could rarely push a pebble through. No test has hit it.
- Nothing tests touch-drag scrolling of the Boards list in portrait.
- The guide test sets a gate half-swung at aim time, but the swing always ends before the pebble arrives, so no case meets a gate already swinging at the drop. Cases where the pebble meets a gate it just flipped all match.

## Small things found while building 0.3.0 (not built yet)

- The Boards list shows two columns at 16:9 and 4:3 (the lock text is too wide for three). A wider screen may get three. Nobody has seen it on a real wide screen yet.

## Notes from the 0.3.1 review (not built yet)

- The stuck rule and the tester gate tool still flip a gate that is settling. The stuck rule must free the pebble, and the aim guide never models it.
- A save made during a drop reloads every gate's settle timer at 0, so after a load a gate can flip a little sooner. The guide reads the loaded state, so it still matches.
- On a 16:9 phone with a side camera cutout in landscape, the HUD moves right but the board does not, so a moved piece can sit a little under the HUD. Phones wider than 16:9 move the board clear.
- Board 14 (Moon Gate) got a little harder: once gates settle, its last bud needs a narrow aim.

## Notes from the 0.4.0 review (not built yet)

- `scripts/board_view.gd` header comment says falls boards keep the pond's gold finale light. The code uses peach (`FALLS_FINALE_LIGHT`).
- The eddy swirl sound has no limit per drop. A split pebble on a three eddy board can overlap a few. Worth a listen on a phone.
- Two bend buds gain fewer than 8 extra aims from their eddy: Falling Steps' middle one and Swirl Gate's right one. A stricter layout could make the bend matter more.
- Cascade Bloom has 56 pieces, not about 65, and reuses Swirl Gate's two gate pens.
- The headless board check ends with "resources still in use at exit". It comes from `check_shell` in `tests/board_check.gd`, which frees `main.tscn` without stopping its music and sound players. Not a game leak.
- Two Swirls has the longest test drop, 10 seconds (cap 16).

## Notes from the 0.5.0 review (not built yet)

- Full Bloom (board 5) and Moon Path (board 12) are easier upright than the difficulty rule allows (tall median 8 and 6 test bot drops against 20 and 15 wide). Accepted for 0.5.0. Bests are shared, so the easier upright board can set the best.
- Turning the phone gives the same board two ways to play. Bests, records and achievements stay one per board.
- Nobody has turned a real phone yet: the swap is tested in the browser and in headless checks only.
- The cloud cache repaints only when the clouds drift or the layout changes. If a phone or browser loses its graphics context with Reduce motion on, the clouds could stay blank until the next change. Repainting on resume would close it.
- During the finale zoom off centre, the pipe moves away from the fixed cloud puff over it, so a longer stub can show for a moment.
- In the tall Moon Garden the sky haze behind the clouds reaches about 4 px below the moon's top quarter, at up to 11 percent. The moon test measures the puffs only.
- The HUD contrast check over the clouds leaves out the hint box.
- The clouds' hash memo grows by about one small entry a row every 11 to 46 seconds of drift, with no bound.
- On a high density phone the cloud cache repaints more often than on this PC (up to about 24 times a second), so it saves less there.

## Kit pieces not taken yet

- The kit Credits screen (kit 1.30.0): a Credits row in Settings, filled from `CREDITS.md`, with the privacy page link.

## Asked for by BC, not built yet

## Ideas to choose from (BC picks by number)

1. Moon Garden: night boards where stones glow only after a pebble touches them. Released in 0.3.0.
2. Waterfall Steps: boards with a current that pushes the pebble. Released in 0.4.0 with swirling eddies.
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
- 2026-12-15: "Yes, release it" for 0.3.0, then "Small fixes first" for the next release.
- 2026-12-16: "Release it" for 0.3.1.
- 2026-12-16: "2 Waterfall Steps". The fourth area is 0.4.0.
- 2026-12-16: the Waterfall Steps picks: swirling eddies (not the Recommended steady streams), same size board with the steps drawn in, morning falls, flowing ribbons, Kalimba Relaxation Music and it opens after Midnight Bloom.
- 2026-12-16: "Release it" for 0.4.0.
- 2026-12-17: asked to improve how the game looks upright, then picked "Tall boards (Recommended)" over "Zoom and follow" and "Tidy only". 0.5.0 Tall boards.
- 2026-12-17: "in vertical display, have clouds or something at the top of the page so the bamboo shoot isnt so long". Clouds upright in 0.5.0.
- 2026-12-17: "Yes, release it" for 0.5.0.
