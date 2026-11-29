# 3DGames · Changelog

[Project home](../README.md) · [简体中文](changelog.zh-CN.md)

## 1.0.1 · 2026-11-27

- On menu subpages, click **[Back]** below the description to go up one level. Press **Esc** to close the menu and return to the table.
- Leaving a stake or poker raise form discards the amount you typed. Only submitting the form applies it.
- Restored unified resource-pack generation on newer CraftEngine versions. Both generator APIs are supported, and the plugin checks the new pack before replacing the previous one.
- Windows source exports preserve the original bytes of all 15 Shogi piece SVGs.

[Release notes and downloads](https://github.com/GoldenEggOVO/3DGames/releases/tag/v1.0.1)

## 1.0.0 · 2026-11-16

- Released 30 tabletop games and variants. Use `/3dgames` to start a solo game, open a multiplayer room, add practice opponents or spectate.
- One Java 25 JAR supports the tested Minecraft 26.x versions of Paper, Purpur, Spigot, CraftBukkit and Folia. Players can join with a vanilla client.

**November 18 asset update (Chicago time).** The plugin JAR and resource pack were updated under the same 1.0.0 version.

- Aligned card hands with their owners’ seats across supported servers, including older Spigot and CraftBukkit builds. Private hands and controls clear when a player leaves viewing range or is waiting for a required resource pack.
- Gave the four card tables solid brown rims and fixed missing particle textures across 264 item models.
- Improved board layout and move handling for Dots and Boxes, Reversi and Shogi.
- Fixed language reloads on Folia so a player who has already opened a new menu keeps it.

[Release notes and downloads](https://github.com/GoldenEggOVO/3DGames/releases/tag/v1.0.0)
