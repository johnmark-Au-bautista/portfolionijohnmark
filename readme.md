# Portfolio game — one house, real collision, achievements (v10)

A retro, walkable portfolio: one continuous house (Bedroom + Living Room
as adjacent zones you just walk between, no door needed), plus a
separate outdoor Yard reached through an opening in the wall. Real pixel
art and your character sprite, all embedded directly in the code so it
works reliably by double-clicking `index.html`.

## Run it
Unzip the project, open the `portfolio-game` folder, double-click
`index.html`. Needs an internet connection (Phaser loads from a CDN) —
all art is bundled in already.

## What changed in v10 (from your feedback)
1. **Bedroom and Living Room are one house now.** They're adjacent zones
   in a single scene — walking from one to the other is just walking,
   no door, no scene transition. Only stepping outside to the Yard is a
   real scene change.
2. **Fixed the centering bug.** The popup windows were sized to the full
   browser window instead of the actual game area, and the outer layout
   had a subtle CSS issue — both fixed, so the game and its windows
   should now be properly centered regardless of your screen size.
3. **"Doesn't feel like going outside" — addressed two ways:** door
   transitions now fade to black and back in (instead of an instant
   cut), and the Yard's entrance point is now well clear of the Contact
   stall, so stepping outside feels like its own moment instead of
   landing right on top of content.
4. **Real collision.** Chairs, tables, the bookshelf, the treasure chest,
   the computer, bushes, appliances, lamp posts — anything marked
   `solid: true` in `rooms.js` — now physically blocks the player.
   You can't walk through furniture anymore.
5. **Decoration cutoff** — rechecked every placement to keep things
   within safe margins from the walls, so nothing should hang off-room
   or get clipped at the edges anymore.
6. **Bedroom laid out as requested** — a table with a computer on it, a
   book beside it, a chair nearby, a bed, a mat, and a plant positioned
   near the walkway into the Living Room.
7. **Living Room (renamed from Study) laid out as requested** — a long
   table with 5 chairs in the middle, a kitchen area (fridge + stove)
   with two windows behind it, the skills bookshelf at the lower-left
   with a drawer beside it, and the way outside is a plain opening in
   the wall instead of a drawn door.
8. **Pokémon-style room reveal, done right this time:** the Living Room
   starts covered in darkness and only reveals — permanently — the
   first time you actually walk into it. The Bedroom (where you start)
   is lit from the beginning.
9. **The old "lighting brightens as you explore" mechanic is gone.**
   Replaced entirely with an achievement system: unlock badges for
   finding each room, viewing each content section, and a final
   "completionist" badge for doing everything. Achievements pop up as a
   small toast in the corner and are all viewable from a new
   "Achievements" icon on the Computer's desktop.

## Honest simplification: the "irregular house shape"
You asked for the house to be a non-square, irregular shape rather than
a plain rectangle. True custom room geometry (like an L-shaped floor
plan) isn't something Phaser does easily with simple rectangles and
tilesprites — building that properly would need a custom collision mesh
and floor mask, which is a bigger job than fits alongside everything
else here. What's actually implemented: the kitchen is a distinctly
zoned corner of the Living Room (windows + appliances clustered
together, visually reading as its own nook) rather than true jutting
wall geometry. Let me know if a real non-rectangular floor plan is worth
a dedicated pass later — it's doable, just bigger than this round.

## How it works
- **Move** with WASD or arrow keys.
- **Walk up to a prop** — a "Press SPACE" prompt appears when close.
- **Walk into a wall opening** to go outside (or back inside).
- **Press SPACE (or click a prop)** to open its window:
  - **Computer** → the retro Desktop (About/Projects/Experience/Skills/
    Contact/Achievements icons)
  - **Framed Photo** → Experience (three chapters)
  - **Treasure Chest** → Projects (AirSentrix quest)
  - **Bookshelf** → Skills
  - **Market Stall** (Yard) → Contact
- **Achievements** unlock as you explore and view content — watch for
  the toast notification in the top corner.

## What's real art vs. placeholder
- **Everything except doors, the kitchen fridge/stove/drawer** — real
  pixel art, embedded in `assetData.js` (including your character).
- **Doors and the kitchen appliances** — procedurally drawn (no matching
  sprite was in the supplied tilesets, and an earlier mining attempt for
  a fridge/sink came out wrong, so these stay simple and readable
  instead).

## Still to come
- **Minimap** and **collectible-card-style popups** — still queued from
  the peteroravec.com reference.
- **Music** — still waiting on a track or direction from you.
- **Character animation** — still a single static frame.

## File map
```
index.html                    entry point, CSS (fixed centering), loads everything
src/main.js                   Phaser config + waits for fonts before starting
src/data/content.js           ALL game text/copy
src/data/assetData.js         ALL real art (incl. your character), base64
src/data/achievements.js      achievement definitions
src/data/rooms.js             room layouts — zones, decor (with solid flags), props, doors
src/scenes/
  BootScene.js                  loading screen, procedural door/kitchen art
  RoomScene.js                  room engine — zones, fog-of-war, collision, doors, achievements
src/ui/
  windowManager.js               retro DOM windows
  achievementSystem.js           tracks unlocks, shows toasts
  contentRenderers.js            builds each window's HTML
```

## Known TODOs
- No player walk-cycle animation.
- No audio yet.
- Windows don't drag.
- True irregular room geometry (see note above) — not done, flagged as
  a bigger follow-up if you want it.
