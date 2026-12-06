<p align="center">
  <img src="assets/banner.png" alt="Battlecrafter — a 3D virtual tabletop" width="100%">
</p>

<p align="center">
  <b>A 3D virtual tabletop that runs in your browser.</b><br>
  The Dungeon Master builds the dungeon, lights the torches and opens the doors.<br>
  The players walk in, in third person, together.
</p>

<p align="center">
  <a href="https://discord.gg/BQv49hSgkd"><img src="https://img.shields.io/badge/Discord-Join%20the%20party-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Join the Discord"></a>
  <a href="https://www.youtube.com/@Battlecrafter3DVTT"><img src="https://img.shields.io/badge/YouTube-Devlogs-CF2E2E?style=for-the-badge&logo=youtube&logoColor=white" alt="Devlogs on YouTube"></a>
  <img src="https://img.shields.io/badge/Status-Pre--alpha-D4A017?style=for-the-badge" alt="Status: pre-alpha">
  <img src="https://img.shields.io/badge/Demo-2027-8B5A2B?style=for-the-badge" alt="Demo in 2027">
</p>

---

> [!NOTE]
> **This repository holds no game code.** Battlecrafter is closed source. This is the public home for the
> changelog, the roadmap, bug reports and feature requests. Found something broken in a playtest?
> [Open an issue](../../issues/new/choose).

## ⚔️ What is Battlecrafter?

Battlecrafter is a virtual tabletop for role-playing games, built in 3D from the ground up. A table sees a real
dungeon: stone corridors lit by torches, doors that swing on their hinges, stairs down to the level below, and the
sun setting over the camp outside.

- **The DM runs the world live.** Place monsters, open and lock doors, light or snuff every torch, set the time of
  day, and take control of any character or monster to move it yourself.
- **Players play their character.** Walk the dungeon over the shoulder or in first person, carry a torch into the
  dark, and look where the DM points.
- **Nothing to install.** The DM starts a game from the website, the players click Join, and the game opens in a
  browser tab.
- **Everyone sees the same table.** A game server keeps one truth for the whole party, so a door opened by the DM is
  open on every screen.

<p align="center">
  <img src="assets/screenshots/hero.webp" alt="A torch-lit dungeon corridor seen over a character's shoulder" width="100%">
</p>

## 🏰 Features

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/screenshots/dm-view.webp" alt="The DM placing mages in front of the garrison gate, with the list of actors open"><br>
      <h3>🎲 The DM's table</h3>
      Place monsters and characters anywhere on the map, on any floor. Select them, drag them, roll initiative, or
      take control of one and walk it with WASD. Call every player's camera to a spot with a single key.
    </td>
    <td width="50%" valign="top">
      <img src="assets/screenshots/map-editor.webp" alt="The Map Editor placing a corridor tile on the grid"><br>
      <h3>🧱 Map Editor</h3>
      Build the dungeon from rooms and corridors, level by level: ground floor, upper floors and the cellars below.
      Change the map in the middle of a session and the players see it change.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/screenshots/torchlight.webp" alt="A character in a dark chamber lit by a single brazier"><br>
      <h3>🔥 Light and dark</h3>
      Torches, braziers, candles and campfires that flicker and can be lit or put out. Characters carry their own
      torch, with real shadows. Underground stays dark.
    </td>
    <td width="50%" valign="top">
      <img src="assets/screenshots/day-night.webp" alt="A knight on a forest road in the afternoon sun, with long shadows across the grass"><br>
      <h3>🌅 Day and night</h3>
      The DM sets the hour and the whole table watches the sun go down, with the moon and sky following it.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/screenshots/doors.webp" alt="The garrison gate at dusk, with the DM's door and light toggles"><br>
      <h3>🚪 Doors, levers and secrets</h3>
      Hinged doors, portcullises, trap doors and secret walls. Open, close or lock them; pull the lever. Every door
      remembers its state between sessions.
    </td>
    <td width="50%" valign="top">
      <img src="assets/screenshots/first-person.webp" alt="A dungeon room seen at eye level: bones on the floor, cobwebs and a brazier"><br>
      <h3>👁️ Through your character's eyes</h3>
      An over-the-shoulder camera that stays out of the walls, and a first-person view one scroll of the wheel away.
    </td>
  </tr>
</table>

## 🗺️ Roadmap

| Stage | What it means | Status |
|---|---|---|
| **Foundations** | Accounts, campaigns, launching a game, the multiplayer server | ✅ Done |
| **The world** | Map Editor, doors, levers, lights, day and night, cameras, DM control | ✅ Done |
| **The first demo** | A four-level dungeon, five premade characters, combat, spells, dice and chat | 🔨 In progress |
| **Playtests** | Full-table playtests with real groups | 📅 2027 |
| **Public demo** | A playable demo anyone can try | 📅 2027 |

The full list of what changed, release by release, is in [CHANGELOG.md](CHANGELOG.md).

## 🐞 Reporting a bug

Thank you for playing. To report a problem, [open an issue](../../issues/new/choose) and pick **Bug report**.
The most useful reports say:

1. What you did, step by step
2. What you expected, and what happened instead
3. Whether you were the DM or a player
4. Your browser and computer (for example *Chrome 131 on Windows 11, RTX 3060*)
5. A screenshot or a short clip, if you can

Ideas are welcome too: pick **Feature request**. For a quick question, the [Discord](https://discord.gg/BQv49hSgkd)
is faster.

## 🛠️ Built with

<p>
  <img src="https://img.shields.io/badge/Three.js-black?style=flat-square&logo=threedotjs&logoColor=white" alt="Three.js">
  <img src="https://img.shields.io/badge/Rogue%20Engine-2B2B2B?style=flat-square" alt="Rogue Engine">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/Rapier-physics-555?style=flat-square" alt="Rapier physics">
  <img src="https://img.shields.io/badge/Bun-000?style=flat-square&logo=bun&logoColor=white" alt="Bun">
  <img src="https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white" alt="Django">
  <img src="https://img.shields.io/badge/Angular-DD0031?style=flat-square&logo=angular&logoColor=white" alt="Angular">
  <img src="https://img.shields.io/badge/Blender-E87D0D?style=flat-square&logo=blender&logoColor=white" alt="Blender">
</p>

## 📜 License

Battlecrafter is proprietary software. © 2026 Altered Reality Studio. All rights reserved.
The contents of this repository (text and images) may not be reused without permission.

<p align="center">
  <br>
  <i>Gather your party. The dungeon awaits.</i>
</p>
