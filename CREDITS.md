# Credits

Pebble Rain is an original game. The pebble maths, the boards, the board drawing, the start screen scene and the
sound effects are made in code for this game. No personal names here (G1.11).

## Music (found through the Patch.gg asset library)

- Start screen: "Water Lily" by Kevin MacLeod (incompetech.com, https://incompetech.com/music/royalty-free/index.html?isrc=USUAN1400035), licensed Creative Commons Attribution 4.0 International (https://creativecommons.org/licenses/by/4.0/). Changed by Patch: converted from MP3 to Ogg Vorbis, credit added to the Ogg comments.
  Changes for this game: level raised to about -18 LUFS for the game's loudness rule (G5.28) and set to loop. File `audio/title.ogg`.
- Gameplay: "Kalimba Relaxation Music" by Kevin MacLeod (incompetech.com, https://incompetech.com/music/royalty-free/index.html?isrc=USUAN1900039), licensed Creative Commons Attribution 4.0 International (https://creativecommons.org/licenses/by/4.0/). Changed by Patch: converted from MP3 to Ogg Vorbis, credit added to the Ogg comments.
  Changes for this game: level lowered to about -18 LUFS with its peaks under -1 dBTP (G5.28) and set to loop. File `audio/play.ogg`.

## Font

- Title font: DynaPuff by The DynaPuff Project Authors (https://github.com/googlefonts/dynapuff), from the Google Fonts repository. Licensed under the SIL Open Font License, Version 1.1 (`fonts/OFL-DynaPuff.txt`, https://openfontlicense.org).
  Changes for this game: a static instance at weight 600, saved as WOFF2 (`fonts/title.woff2`).

## Made for this game

- Pictures: the painted pond backdrop (`art/backdrop.jpg`) and the app icon, made with Nano Banana (Google Gemini) for this game from its own approved reference art.
- The Bamboo Grove backdrop (`art/backdrop_grove.jpg`): golden hour in the bamboo grove, painted with Nano Banana (Google Gemini) for this game from BC's pick. Our own.
- Sound effects: stone and kalimba, made in code by `tools/make_sfx.py` (`audio/sfx/`).
- The bamboo gate sounds (`audio/sfx/gate_open.wav`, `audio/sfx/gate_shut.wav`): a hollow bamboo tock with a low kalimba note, made in code by `tools/make_sfx.py`. Our own.
- The Moon Garden backdrop (`art/backdrop_garden.jpg`): a full moon over the garden pond with white moonflowers by the reeds, painted with Nano Banana (Google Gemini) for this game from BC's pick. Our own.
- The moon stone glow sound (`audio/sfx/glow.wav`): a soft high glassy chime with a light shimmer, made in code by `tools/make_sfx.py`. Our own.
- The Waterfall Steps backdrop (`art/backdrop_falls.jpg`): a wide gentle waterfall stepping down mossy ledges into a calm pond in soft morning light, painted with Nano Banana (Google Gemini) for this game from BC's pick, then made readable by `tools/make_falls_backdrop.py`. Our own.
- The eddy sound (`audio/sfx/eddy.wav`): a soft swirl of water with a faint low kalimba note, made in code by `tools/make_sfx.py`. Our own.
- The tall backdrops for upright phones (`art/backdrop_tall.jpg`, `art/backdrop_grove_tall.jpg`, `art/backdrop_garden_tall.jpg`, `art/backdrop_falls_tall.jpg`): the four areas painted upright with Nano Banana (Google Gemini) for this game from the approved wide backdrops, then made readable by `tools/make_tall_backdrops.py`. Our own.

## Tools

- Godot Engine 4.7. https://godotengine.org (MIT licence)
