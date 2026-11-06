Visual Snails let you make **video calls** and watch **camera streams**. The picture is a projected screen that floats in front of the snail.

## The Snails
| Snail | What it does |
|---|---|
| **Visual Transponder Snail** | The projector. Has a snail number, can call other visual snails and tune in to camera streams. |
| **Visual Transmission Transponder Snail** | The camera. Streams what it sees to any projector snail that tunes in. Has no number. |

Both come with or without a **Transmitter**. Only the version *with* Transmitter connects to wire (see [[Wireing]]). Recipes are on the [[Crafting]] page, and every visual snail can be dyed ([[Dyeing Snails]]).

## Video Calls
- Right-click a placed Visual Transponder Snail to open the dial screen. It's the same keypad as a phone snail; a visual snail gets its own number the first time it's used, and keeps it when you pick it up and place it again (see [[Calling]]).
<img width="1280" height="720" alt="2026-11-05_23 39 42" src="https://github.com/user-attachments/assets/dc073eb8-4c3d-451d-bcc1-3bb43790ca83" />
- Phone snails and visual snails are **two separate networks**. Dialing the wrong kind plays the busy tone and tells you the call bounced.
- The other snail has to be loaded, in the same dimension and within 64 blocks, because your game draws the picture from its surroundings.
- Right-click a ringing snail to answer and right-click again to hang up.
- Players near a projector can watch the call.

## Camera Streams
The Visual Transmission Transponder Snail works like a TV camera:
- **Right-click** to start streaming and right-click again to stop (everyone watching is disconnected).
- **Crouch + right-click** opens its menu: see whether it's Active or Idle, how many are watching, and give the stream a name (it defaults to "*Your name*'s Stream").
- A camera never transmits its viewers' voice or picture. It is one-way and silent.
- Open a projector's dial screen to find the **stream list**. It shows the streams on air in your dimension, with their names and viewer counts. Click to select, double-click (or press Tune) to watch. Clicking the projector leaves the stream.
- **Three saved boxes**: select a stream, then click one of the three flashing boxes to save it. The round button next to a box tunes straight to it. They're saved on that snail, so anyone using it sees the same three.
- Audio works at any distance within the dimension. For the picture, the camera's surroundings need to be loaded on your computer; if not, the screen shows "no signal" static until you get closer or the server relays the picture (see [[Config]]).
- Streams switch off when the server restarts.

### Private Streams
Crouch + right-click a camera and set its **Visibility** to *Private (invite only)*. 
<img width="1280" height="720" alt="2026-11-05_23 41 49" src="https://github.com/user-attachments/assets/cb7a9e40-c9f2-4e2c-916e-e1c1149df73b" />
Then add the snail numbers of the Visual Transponder Snails that may watch (up to 32). Others can't see it in their list at all. Invited streams show in **orange**. Removing a number or going private disconnects anyone not invited. A Black Transponder Snail can still tap a private stream.

## Projector Settings
Crouch + right-click an idle projector to open its settings.
<img width="1280" height="720" alt="2026-11-05_23 40 30" src="https://github.com/user-attachments/assets/9b5d2913-4660-4658-9c26-0094465819e0" />
- **Four arrows** move the screen left, right, up and down by quarter-block steps, up to 3 blocks each way. Hold to keep moving.
- **Zoom bar** (left of the panel): click the top half to make the screen bigger and the bottom half to make it smaller. The mouse wheel also zooms. The marker beside the bar shows where you are in the range.
- **Centre button** puts the screen back in its original position and resets the zoom.
- The box under the panel shows the screen's size and distance (e.g. "4 x 4 blocks, 1.5 away"). When nothing is behind the snail it holds an **Extra depth** slider instead.
- The 3D preview shows the result. Drag it to turn it.
- The projector's lens turns to point at where you've moved the screen.

Bigger screens are possible the further the snail is from a wall. The largest size is limited by the server (default 20 blocks).

## Tapping and Protecting
- A Visual Transponder Snail with Transmitter **wired to a Black Transponder Snail** becomes its screen for tapping video calls and streams (split screen for calls). That snail then only displays. See [[Tapping Calls (Black Transponder Snail)]].
- A Visual Transponder Snail with Transmitter **wired to a White Transponder Snail** is protected: tappers see static. See [[Protecting Calls (White Transponder Snail)]].
- A Horned snail's jamming also dissolves the picture into static: [[Jamming (Horned Transponder Snail)]].

## Performance
Video is drawn on each player's computer. If it costs you frame rate, lower the video settings on the client config; server owners can set limits too. Both are listed on the [[Config]] page. By default, distant and small screens drop in quality automatically.

## Tips
- Point a camera at a base entrance and tune a projector in your house to it.
- `/snailnumber` shows which kind each number is — see [[Advanced]].
