# 3DGames · Server guide

[Project home](../README.md) · [简体中文](server.zh-CN.md)

## Compatibility

| Server | Tested Minecraft versions | Result |
| --- | --- | --- |
| Paper | 26.1.1, 26.1.2, 26.2, 26.3 | Supported |
| Purpur | 26.1.2, 26.2, 26.3 | Supported |
| Spigot / CraftBukkit | 26.1, 26.1.1, 26.1.2, 26.2, 26.3 | Supported |
| Folia | 26.1.2, 26.2, 26.3 | Supported |

Requires **Java 25**. Across the 20 combinations above, card orientation and gameplay traces for all 30 games matched Paper 26.2. The release passed 1,472 Java tests and 147 asset checks.

Spigot / CraftBukkit 26.1 and 26.1.1 were rebuilt from exact official historical commits; the current BuildTools entries with those names resolve to 26.1.2. Paper currently provides no 26.1 build, and Purpur / Folia provide no 26.1 or 26.1.1 builds. This table covers specific builds, not every historical build, snapshot or future version.

Paper / Purpur checks use proxy players with real worlds and entities; Spigot / CraftBukkit use actual ServerPlayer objects and in-memory connections. Folia 26.3 additionally passed two graphical clients through menus, pack downloads, cameras, directional input, cross-region actions and reconnect/restart recovery. The other Folia versions cover actual region entities and saved-game recovery. Automated checks and visual, audio and interaction acceptance are separate.

Server differences live in `Core/platform/`; menus and game rules are shared. Folia routes table work to its owning region and player work to the player's scheduler. Optional plugins must also support the selected server.

Some native asynchronous teleports on Folia do not fire `PlayerTeleportEvent`, a reproduced [upstream limitation](https://github.com/PaperMC/Folia/issues/490). Other plugins that cancel teleports through this event need separate checks. Replace JARs with a full server stop and restart; third-party hot-unload tools are outside the matrix.

## Install

1. Use Java 25 and a server from the table above. Download the plugin JAR from [GitHub Releases](https://github.com/GoldenEggOVO/3DGames/releases), or follow the [development guide](development.md) to build it locally.
2. Stop the server and back up worlds and `plugins/3DGames/`.
3. Put one `3DGames-*.jar` in `plugins/`; do not install `original-*.jar`.
4. Start the server and run `/3dgames`. Choose Single Player or Multiplayer. Set `language: zh_CN` for Chinese.

The plugin alone provides vanilla models. For resource-pack models, optionally install CraftEngine; default `auto` mode selects mixed rendering and joins its unified pack. See [Optional resource pack](resource-pack.md).

## Commands and permissions

| Command | Purpose |
| --- | --- |
| `/3dgames [menu]` | Open the native menu |
| `/3dgames create <kind> [players]` | Create a room |
| `/3dgames join <room-prefix>` | Join an open room |
| `/3dgames ready` / `bots` | Toggle readiness / fill bot seats as host |
| `/3dgames resume` / `leave` | Return to your table / leave the room |
| `/3dgames rematch` | Ready for a rematch |
| `/3dgames move <action>` | Play a legal rule action, e.g. `drop:3` |
| `/3dgames rules [kind]` | Show rules |
| `/3dgames reload-language` | Administrator language reload |
| `/3dgames reload-pack` | Administrator pack rebuild and resend |
| `3dgames status` | Inspect room count from the console |

Game IDs: `xiangqi`, `gomoku`, `chess`, `ludo`, `checkers`, `draughts`, `reversi`, `go`, `go9`, `go13`, `connectfour`, `color-eight`, `mahjong`, `yacht`, `doudizhu`, `liars-bar`, `texas-holdem`, `2048`, `mancala`, `nine-mens-morris`, `dots-and-boxes`, `mastermind`, `hex`, `memory`, `backgammon`, `battleship`, `klondike`, `shogi`, `mini-shogi`, `monopoly`. `checkers` selects Chinese Checkers; `go` selects 19×19 Go.

Example: `/3dgames create connectfour`, then `/3dgames bots`. Command creation uses default rules; use the menu to customize rules. Tab completion suggests games, player counts, rooms and legal actions. `3dgames.use` defaults to everyone. `3dgames.admin` defaults to operators and controls administration and language reloads.

## Configuration and languages

Settings live in `plugins/3DGames/config.yml`:

| Key | Default | Purpose |
| --- | --- | --- |
| `language` | `en_US` | Language catalogue under `languages/` |
| `max-rooms` | `12` | Maximum rooms |
| `reconnect-seconds` | `120` | Offline return grace period |
| `idle-room-minutes` | `30` | Idle room timeout |
| `turn-seconds` | `60` | Default turn timeout; games may apply their own limits |
| `sounds.enabled` | `true` | Enable game and interface sounds |
| `sounds.volume` | `1.0` | Volume multiplier from 0 to 1 |
| `rendering.mode` | `auto` | Mixed rendering with enabled CraftEngine, otherwise vanilla; optional overrides: `vanilla`, `mixed`, `resource-pack` |
| `rendering.resource-pack.source` | `craftengine` | CraftEngine's unified pack; optional `local` standalone hosting or `external` ZIP |
| `rendering.resource-pack.url` | Empty | External-mode URL for the ZIP matching the JAR |
| `rendering.resource-pack.local.port` | `8137` | Standalone download port used only by `local` delivery |
| `rendering.resource-pack.local.public-url` | Empty | Optional public base URL; empty uses the player's connection hostname and download port |

Set `language: zh_CN` for Simplified Chinese. Edit the generated `languages/en_US.yml` or `languages/zh_CN.yml`, or copy a catalogue to another language name. Preserve message keys and placeholders such as `{player}`. MiniMessage colors and legacy color codes are supported; language files cannot define callbacks or commands.

Run `/3dgames reload-language` after editing translations or the selected language. Other settings require a restart. Missing entries in the standard English and Chinese catalogues use their bundled translations without rewriting your files. Other languages fall back to English. Invalid reloads keep the previous language. Menu layouts are defined in code, while captions and descriptions come from language files.

`rooms.json` stores rooms, table locations and action history. `table-map-ids.yml` stores the plugin's map allocations. Optional paid games also create `economy.json`, the payment journal. Preserve these files when upgrading; do not edit generated records while the server is running.

## Optional economy and placeholders

Vault and PlaceholderAPI are optional server plugins, with no client installation required. Their APIs are compile-time dependencies and are not bundled in this JAR. Vault also needs an enabled economy provider. Standard Vault-compatible providers use the same economy interface; individual implementations still require compatibility testing.

Economy is disabled by default. To enable it, edit `config.yml` and restart:

```yaml
economy:
  enabled: true
  stakes:
    enabled: true
    minimum: 1.0
    maximum: 1000.0
```

All games share the administrator's positive amount limits. New rooms start at **0**. Hosts select the room amount; every player must confirm before the next start. Bots require amount 0. Tabletop distributes only the player-funded pot. Poker chips and Mahjong points remain in-game scores.

Leaving during play forfeits and ends the game; remaining opponents split the pot. Doudizhu forfeits follow teams after the landlord is selected, or individual opponents before bidding ends. Disconnecting or leaving the table world pauses play for `reconnect-seconds` (120 by default). Players who do not return in time forfeit together; if everyone expires, the game draws and refunds. Restored active games receive a fresh grace period after restart. Splits use the provider's currency precision, with leftover smallest units assigned in original seat order.

Draws, administrator cancellations and failed starts refund confirmed charges. Resigned players may join another room while opponents retain the finished table and receipts; incomplete tables must be recreated. Normal rematches require another confirmation from every player and charge as a new game. Listings show each player's stake and the full-table pot; balances and shortfalls are private. Receipts separate paid stakes, received refunds, received pot shares, confirmed net changes and pending payouts. Leaving a finished table does not reverse settled payments.

`economy.stakes.enabled` controls the Tabletop host amount editor. Legacy fixed-price rooms and their journals remain readable; every newly created room starts at amount 0.

Each game captures its amounts and participants. Known rejected payments retry every 30 seconds or after restart. Vault has no transaction idempotency key: crashes or provider exceptions can leave a payment uncertain. These records remain in `economy.json` and are **not automatically repeated**; an administrator must compare them with the provider's records. Corrupt or unwritable journals block paid games and retain the original data. Tabletop journals use schema 2 and can read legacy schema 1. Do not downgrade with payment records to a JAR without schema 2 support; it will reject the journal.

Language files use the keys from the current bundled catalogue. Leave notices use `menu.leave.lobby`, `menu.leave.active`, `menu.leave.finished` and `menu.leave.refund` for the corresponding room state.

With PlaceholderAPI installed, the built-in `3dgames` expansion registers automatically and survives `/papi reload`. Examples:

| Placeholders | Values |
| --- | --- |
| `%3dgames_rooms%`, `%3dgames_players%` | Room count and human seat count, including offline seats |
| `%3dgames_in_room%`, `%3dgames_room_id%`, `%3dgames_room_name%` | Membership, full room UUID and localized room name |
| `%3dgames_game%`, `%3dgames_game_id%` | Localized game name and stable game ID |
| `%3dgames_state%`, `%3dgames_state_id%` | Localized phase and stable lowercase phase ID |
| `%3dgames_room_players%`, `%3dgames_room_humans%`, `%3dgames_room_bots%`, `%3dgames_room_capacity%` | Total seats, human seats, bots and capacity |
| `%3dgames_ready%`, `%3dgames_your_turn%`, `%3dgames_turn_player%` | Readiness, active turn ownership and current player name |
| `%3dgames_economy_available%`, `%3dgames_balance%`, `%3dgames_balance_formatted%` | Provider availability, raw balance and provider-formatted balance |

Room values refresh once per second. Requested balances refresh through plugin-scheduled tasks at most once every five seconds; the first request returns an empty string until the next refresh. No provider returns an empty balance. Missing membership returns empty text, zero counts or `false`; unknown placeholders remain unresolved. Placeholder callbacks only read immutable snapshots and never expose hidden hands or run provider/database operations.

## Updating

Stop the server and back up the complete plugin data directory before replacing the JAR. Preserve current configuration, custom translations, rooms and other plugins. Current schema 1 room files remain supported; retired game formats are not automatically converted. Validate a backup against the candidate JAR before updating:

```sh
java -cp target/3DGames-1.0.1.jar GoldenEggOVO.TDGames.Multiplayer.room.RoomReplayVerifier /backup/3DGames/rooms.json
```

For external delivery, update the matching ZIP and its URL as well. Unified and local delivery fill missing files from the JAR. After startup, check restored rooms, menus and table actions before removing the backup.
