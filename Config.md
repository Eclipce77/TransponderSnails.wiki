## Server Config _(transpondersnails-server.toml)_

Server owners can adjust:

- Calling ranges (interaction range, ring timeout, and voice range for both placed and handheld snails).
- Whether the phone-style audio filter is applied to calls.
- Black Transponder Snail interception ranges (baby, adult held, and adult wired min/max).
- Horned Den Den Mushi jamming: range, extra range per Lightning Rod, maximum range, creature range and fade time — see [[Jamming (Horned Transponder Snail)]].
- Video call limits for Visual snails: maximum resolution, frame rate, view distance, screen size, how many calls run at once, and the relay for far-away cameras — see [[Visual Snails]].
- Spawn rates, group sizes, allowed dimensions, and allowed biomes for each creature, plus the ability to disable any of them entirely.

## Client Config _(transpondersnails-client.toml)_

Each player can independently set:

- **Enable Numpad** — lets you use your keyboard's numpad (0–9) to enter numbers on the dial screen, in addition to the main number row. Off by default.

- **Video performance** — *Adaptive quality* (lowers resolution of far or small screens and when your frame rate drops, on by default), *Max resolution* (256–2048, default 1024) and *Max active feeds* (how many video feeds your computer draws at once, default 4). Video is drawn on your computer, so lower these if video calls cost you frame rate. The server can set a lower limit.

Client settings can be changed from the mod's options screen in the Mods menu, and don't require a server restart or affect other players.

***

### _(LEGACY) Spawn Sections Renamed_
The Black and Baby Black snails' spawn settings now live in sections named after the creatures (`black_den_den_mushi` and `baby_black_den_den_mushi`). Server owners who had customised the old Black Transponder Snail spawn sections should re-apply those changes in the new ones; a snail that was disabled in the old list stays disabled.
