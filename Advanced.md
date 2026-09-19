Advanced usage of mod functions


# Managing Snail Numbers
 
Numbers are normally random and permanent: a snail gets one the first time it's activated, and the mod's registry keeps track of which numbers are taken so the auto-generator never hands out a duplicate. Server owners have two ways to override that.
 
### The `/snailnumber` Command
 
This is the safe, built-in way to inspect and manage the number pool. The base command requires permission level 2; `remove` requires level 3; `clear` requires level 4.
 
- `/snailnumber list [page]` — lists every currently assigned number, paginated.
- `/snailnumber stats` — shows how many numbers are assigned vs. still available.
- `/snailnumber lookup <number>` — shows which snail currently owns a number.
- `/snailnumber find <player>` — lists every snail number a specific player owns.
- `/snailnumber remove <number>` — frees a number by removing its current assignment. This is how you make an already-taken (and therefore normally excluded) number available again.
- `/snailnumber clear` — wipes **every** assignment on the server. It asks for confirmation (`/snailnumber clear Y` to confirm, `/snailnumber clear N` to cancel) within 30 seconds. This affects every player's snails at once — use with real caution.
- `/snailnumber help` — prints this list in-game.
### Forcing a Specific Number onto a Snail
 
To hand someone a snail with a chosen number — including one that's currently excluded from random assignment because it's already taken — combine the command above with the NBT technique from earlier on this page:
 
1. If the number you want is already assigned to another snail, free it first:
```
   /snailnumber remove 1234
```
2. Give the new snail that number directly, along with a made-up ID so the game treats it as already-activated instead of generating a fresh number the first time it's used:
```
   /give @s transpondersnails:transponder_snail{cached_snail_number:1234,snail_uuid:[I;0,0,0,1234]}
```
   Any unused ID works for the `snail_uuid` value — it just needs to be one no real snail already has.
 
This guarantees what's shown on that specific item right away. Since incoming calls are routed by checking the registry for who owns a number, it's worth confirming with `/snailnumber lookup <number>` that nothing else currently has a claim on it, so you don't end up with two snails quietly sharing the same number.

# NBT

## NBT Dyeing
 
Beyond right-click dyeing, a snail's colors are also just NBT data, so you can set them directly with commands — handy for handing out a snail with a specific look, or fixing one that ended up wrong.
 
### Den Den Mushi (creature)
 
Target the entity and merge in `BodyColor` (HEX Color value) and/or `ShellColor` (a dye ID, 0–15):
 
```
/data merge entity @e[type=transpondersnails:den_den_mushi,limit=1,sort=nearest] {BodyColor:16750848,ShellColor:5}
```
 
### Snail Items (handheld or in your inventory)
 
Give yourself one pre-colored using `/give` with the same tags:
 
```
/give @s transpondersnails:black_transponder_snail{ShellColor:5}
```
 
The Portable Black Transponder Snail also has a separate `BandColor` (also a dye ID, 0–15) for its wrist strap, independent of the shell.
 
### Placed Transponder Snail Blocks
 
Once a Transponder Snail is placed, target the block position instead:
 
```
/data merge block ~ ~ ~ {shell_color:5}
```
 
Note the lowercase `shell_color` here — placed blocks store this tag a little differently from items and creatures. If a command doesn't seem to take effect, that's the first thing to check.
 
### Dye Color IDs
 
| ID | Color | ID | Color |
|---|---|---|---|
| 0 | White | 8 | Light Gray |
| 1 | Orange | 9 | Cyan |
| 2 | Magenta | 10 | Purple |
| 3 | Light Blue | 11 | Blue |
| 4 | Yellow | 12 | Brown |
| 5 | Lime | 13 | Green |
| 6 | Pink | 14 | Red |
| 7 | Gray | 15 | Black |
 
### Checking What's Already There
 
To see a snail's current NBT before changing it, hover over the item and press **F3+H** for advanced tooltips, or use **F3+I** to copy its full data to your clipboard. For a placed block, `/data get block <x> <y> <z>` prints its stored data to chat.
 
Only the color tags above are meant to be edited by hand. The call number shown in a snail's tooltip is generated and tracked by the mod's own registry — editing it directly through NBT can leave the tooltip out of sync with what the snail is actually registered as, so it's best left alone.
