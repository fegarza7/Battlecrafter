# Changelog

What changed in Battlecrafter, newest first. Dates are year-month-day.

## v0.1.6 — 2026-12-07 — Cameras and controls

Changes from our players' feedback after the first online game.

### Added
- **Camera settings**: the camera can now be changed in the game, under Settings → Camera: the view (over the shoulder or from behind), where it looks, and how it moves when you turn.
- **Look at your character**: hold **Shift** to free the camera and see your character from any side.

### Improved
- **First person**: a clearer view for every character; hats, masks and hoods no longer get in the way.
- **Characters**: sizes and animations were adjusted, so every character fits through doors.
- **Running**: press **R** to switch between walking and running.
- **Website**: players now see the Join Game button before the DM starts the game, with a note that the game has not started yet.

### Fixed
- **Daylight below ground**: the sky no longer shows through gaps and grates in the dungeon.
- **Characters**: parts of a character no longer disappear near the edge of the screen.

## v0.1.5 — 2026-12-06 — Faster first load

The map now shows up much sooner on a first visit.

### Added
- **Progressive texture loading**: the world appears with lighter textures first and sharpens to full quality while you play, for players and the DM alike.

### Improved
- **A much smaller first download**: far less has to arrive before the map appears. The full-quality textures follow in the background, at a gentle pace that leaves room for the game itself.
- **Returning players**: when your browser already has the full-quality textures, the map opens at full quality right away and nothing is downloaded again.
- **Moving between maps**: when the DM brings the party to a new map, it loads the same way: it appears first and sharpens afterwards.
- **Project page**: the README now shows real screenshots of the game.

### Good to know
- A private (Incognito) window keeps very little between visits, so the textures are fetched again each time. Use a normal window for the fastest loads.

## v0.1.4 — 2026-12-06 — Session handling and stability

Improvements from our first online game.

### Improved
- **Overall session handling improvement**: joining a game, reloading the page and coming back after a short disconnect.
- **Loading screen**: clearer feedback while a first load is in progress.
- **Characters**: characters that are changed or removed are kept in step with the game.
- **DM tools**: small improvements to managing tokens in the camp.
- **General stability and performance improvements.**

## v0.1.2 — 2026-12-02 — Performance Increase

### Added
- **Settings**: a gear in the top bar opens Settings, for players and the DM. Test what works for you, it's auto saved. (we recommend using a dedicated GPU but you need to enable it via Windows -> Settings -> Display -> Graphics -> Chrome -> Performance GPU.)
- **Resolution**: draw the world at 240p up to 4K, or at your screen's own resolution. This is the biggest step in framerate, playing at 30fps is very much feasible in any integrated GPU.
- **Automatic step down (experimental)**: a first visit starts on Balanced. If the frame rate stays low and you have not chosen anything yourself, the game switches to Best performance once and tells you... If you feel like this is affecting your gameplay, leave us a bug report.

### Changed
- **Less work per frame**: the walls, floors and props of the map are now drawn in a few large groups. This is a huge processor performance increase.
- **A lighter map**: We rebuilt bad asset models that were high poly into low poly (trees, assets in general).
- **The ground**: the yard's ground is now one surface where grass, moss, dirt and rock fade into each other. Our compression efforts were causing issues with the textures, it's fixed now.
- **Sun shadows** are drawn around your camera, within a range. This might look weird if you are flying high as a DM.
- **Lights** were revamped.
- **Fewer lights** close to you, this increases performance in integrated GPUs.
- **Shadows** are now a ShadowMap that redraws only when players or other things move.

### Known limits
- On a laptop with integrated graphics (we test on an Intel Iris Xe), expect about 30 FPS at full resolution and about 50 at half. Lower the resolution in Settings for a smoother game.

## v0.1.1 — 2026-11-30

### Fixed
- **Signing up**: a new account now starts logged in. Before, the dashboard opened but creating a campaign failed until you logged out and back in. ([#1](https://github.com/fegarza7/Battlecrafter/issues/1))

### Changed
- **Logged out after a while**: when your login runs out (4 hours without activity), the website now takes you to the login page and says so, instead of leaving you on a page where nothing works.

## v0.1.0 — 2026-11 — The world comes alive

### Added
- **Map Editor** for the DM: build the dungeon from tiles, floor by floor.
- **Doors**: hinged, sliding and folding doors, portcullises and secret walls. Open, close, lock, and choose how each one opens.
- **Levers** that move and stay where they were pulled.
- **Map lights**: torches, braziers, candles, lanterns and campfires, each with its own colour and reach. One switch puts them all out.
- **Carried torches**: press **T** to light your character's torch, with real shadows.
- **Day and night**: the DM sets the hour and the sun angle; the sky, sun and moon follow. Optional shadows for the whole map.
- **Cameras**: over-the-shoulder view that stays out of walls, first person, and the DM's free camera with a zoom lens.
- **Pay attention**: the DM points at something and every player's camera turns to look at it.
- **DM take-control**: the DM can drive any character or monster, jump included, and return to the DM view with **0**.
- A loading screen when entering a scene, so the map appears ready instead of in pieces.

## 2026-07 to 2026-10 — Pause

Development paused while the studio moved countries.

## Before 2026-07 — Foundations

### Added
- Accounts, campaigns, invitations and premade characters on the website.
- Start Game / Join Game: the game opens in a new browser tab with a one-time ticket.
- The multiplayer game server: one room per campaign, movement checked by the server, scenes, initiative, and auto-save.
