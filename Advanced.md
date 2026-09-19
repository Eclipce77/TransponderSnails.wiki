## NBT Modifiers
 
Beyond right-click dyeing, a snail's colors are also just NBT data, so you can set them directly with commands — handy for handing out a snail with a specific look, or fixing one that ended up wrong.
 
### Den Den Mushi (creature)
 
Target the entity and merge in `BodyColor` (a full RGB integer) and/or `ShellColor` (a dye ID, 0–15):
 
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
