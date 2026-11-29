# 3DGames · Development

[Project home](../README.md) · [简体中文](development.zh-CN.md)

## Build

Install **JDK 25, Maven 3.9+ and Python 3.12+**. The first build needs access to dependency repositories; a populated cache allows offline builds. Packaging uses only Python's standard library; asset checks and native-head tools also need Pillow.

```sh
python tools/build.py
```

Use `python3` on Linux if needed. The script cleans old output, packages the default pack, compiles and runs Java tests, then verifies the JAR/ZIP checksums. It uses adjacent workspace Maven/cache installations when present, otherwise `PATH`; the JDK is detected through `JAVA_HOME` or `PATH`.

For a manual build, complete each step before the next:

```sh
mvn -B -ntp clean
python tools/package_resource_pack.py
mvn -B -ntp package
```

Generate the pack before compiling. Maven embeds `target/3DGames-resource-pack.zip` and its checksum; Maven alone does not generate this ZIP from the asset directory.

| Output | Purpose |
| --- | --- |
| `target/3DGames-1.0.1.jar` | Installable plugin with its default pack |
| `target/3DGames-resource-pack.zip` | Client pack for inspection or external hosting |
| `target/resource-pack-manifest.json` | Resource inventory, dimensions and digests |
| `target/surefire-reports/` | Java test results |

Asset checks and source export:

```sh
python -m unittest discover -s tools/tests -v
python tools/package_source.py
```

Source export needs Git and a Git checkout, producing `target/3DGames-source.zip`. It includes current source and uncommitted new files, excluding ignored build outputs, logs and runtime data. Identical files produce identical resource ZIPs in the same Python environment.

Build scripts do not deploy servers. There are no GitHub Actions workflows; pushing source does not automatically build or publish a Release.

## Source layout

```text
3DGames/
├── src/             Plugin code, defaults, translations and Java tests
├── resource-pack/   Editable client pack, item registrations and source artwork
├── docs/            Player, server and developer guides
├── tools/           Build scripts, native card tools and verification
├── target/          Generated JARs, ZIPs and test results
├── pom.xml          Maven build configuration
├── README.md        English documentation
├── README.zh-CN.md  Chinese documentation
└── LICENSE          Code license
```

| Directory | Contents |
| --- | --- |
| `src/main/java/GoldenEggOVO/TDGames/` | Application services in `Core/`, personal games in `Singleplayer/`, room games in `Multiplayer/`, and common sessions/rendering in `Shared/`; `src/test/java/` follows the same structure |
| `Shared/interaction/` and `Shared/render/` (Java) | Table input and legal move selection in `BoardSelection`; display geometry and per-player overlays in `TableView` |
| `src/main/resources/` | Plugin metadata, defaults, translations and native model data |
| `src/main/resources/vanilla-models/` | Native fixed geometry grouped under `tabletop/` and `shared/`; `index.json` maps model IDs to files |
| `resource-pack/assets/` | Client models, items, textures and sounds; `pack.mcmeta` describes the pack |
| `resource-pack/craftengine/` | Default item registrations bundled in the JAR and installed automatically |
| `resource-pack/originals/` | Original artwork, SVGs, recordings and native card source images, grouped under `tabletop/` and `shared/`; excluded from the client ZIP |
| `resource-pack/licenses/`, `sources.json` | Bundled attribution and source, checksum and license records |
| `tools/*.py` | Full build with `build.py`, client pack packaging with `package_resource_pack.py` and source export with `package_source.py` |
| `tools/native_heads/` | Native card skin slicing and optional MineSkin texture generation |
| `tools/tests/` | Python asset and build checks, the Minecraft model parser under `client/` and isolated Purpur checks under `server/` |

Historical deliveries and runtime records are stored outside the repository. The source tree contains the files needed to maintain the current version.

### Finding the code

Plugin packages are under `src/main/java/GoldenEggOVO/TDGames/`; all paths below are relative to that directory. Tests follow the same structure.

```text
TDGames/
├─ TDGamesPlugin.java   Plugin assembly, event registration and cleanup
├─ Core/               Game coordination, commands, shared menus, packs and common services
├─ Singleplayer/       2048/Klondike rules, personal progress and solo menus
├─ Multiplayer/        Multiplayer rules, rooms, preparation/reconnection, bots, payments and room menus
└─ Shared/             Mastermind/Memory rules, common sessions, models and input
```

| Change | Start here |
|---|---|
| Startup and configuration | `TDGamesPlugin.java` |
| Commands and Tab suggestions | `Core/command/` |
| Server compatibility and scheduling | `Core/platform/`; Paper and Bukkit Dialog backends share menu definitions |
| Game creation and mode routing | `Core/game/GameFactory.java` and `GameService.java`; IDs, order and player counts in `Shared/game/GameCatalog.java` |
| Personal sessions and progress | `Singleplayer/SingleplayerService.java` and `Singleplayer/progress/SoloProgressStore.java` |
| Multiplayer preparation, reconnection and persistence | `Multiplayer/MultiplayerService.java`, `Multiplayer/room/RoomStore.java` and `RoundActions.java` |
| Common session state and table execution | `Shared/session/GameSession.java`, `SessionHistory.java` and `SessionRuntime.java` |
| Game rules and legal actions | `Singleplayer/game/<game>/`, `Multiplayer/game/<game>/`, `Shared/game/mastermind/` and `Shared/game/memory/` |
| Clicks, hovering and table input | `Shared/interaction/TableWorldController.java` |
| Joining rooms and opening menus at tables | `Shared/interaction/TableAccessController.java` |
| Player focus camera, collision and state restoration | `Shared/interaction/TablePlayerController.java` |
| Menu pages and buttons | `Core/menu/GameMenus.java` routes shared pages; `Singleplayer/menu/SoloMenus.java` and `Multiplayer/menu/RoomMenus.java` own mode actions; `Core/menu/GameMenuWindow.java` adapts windows |
| Multiplayer amount input | `Multiplayer/menu/PokerRaiseWindow.java` and `StakeWindow.java` |
| Fee, balance and settlement text | `Multiplayer/menu/RoomEconomyText.java` and `Multiplayer/economy/RoomPaymentLedger.java`; Vault/PAPI integration in `Multiplayer/integration/` |
| Board display and viewer privacy | `Shared/render/TableView.java`, `Core/render/DisplayAudience.java` and `Core/render/PlayerViews.java` |
| Board coordinates, hit regions and piece geometry | `Shared/render/TableGeometry.java` and `BoardPieceModels.java` |
| Native board map artwork and map ID caching | `Shared/render/BoardMapArtwork.java` and `BoardMapStore.java` |
| Card, Mahjong and dice layouts | `Shared/render/cards/`, `Shared/render/mahjong/` and `Shared/render/dice/` |
| Resource-pack loading, delivery and CraftEngine integration | `Core/pack/ResourcePackService.java`; `Core/pack/PackedModels.java` reads the standalone model catalogue |
| Packed model selection and display | `Shared/render/packed/BoardModelKeys.java` and `PackedDisplay.java` |
| Bots, sounds and translations | `Multiplayer/bot/`, `Shared/audio/` and `Shared/text/`; player text in `src/main/resources/languages/` |

The normal action flow is input → `Core/game/GameService` mode routing → singleplayer or multiplayer validation → common runtime rule execution → mode-specific saving and view updates. Singleplayer owns personal progress; multiplayer owns readiness, reconnection waiting and settlement. Both modes share player occupancy and table allocation. Membership, readiness, absence and departure collections are read-only to consumers. Game rules do not depend on Bukkit; rendering does not determine whether a move is legal.

Shared card heads live in `Core/render/PlayingCardHeads.java`; display audiences query pack modes through `ResourcePackState`. Mahjong public-tile layouts, table geometry and native tile patterns live in `Shared/render/mahjong/MahjongLayout.java`, `MahjongTableFurniture.java` and `MahjongTilePatterns.java`.

`Core/platform/` wraps native Dialogs, messages, events and scheduling. `Core/render/PlayerViews.java` captures player snapshots and `DisplayMovement.java` handles display movement. `Shared/interaction/TableChunks.java` owns shared chunk tickets; `TableWorldController.java` executes table actions after their region is ready.

`Core/economy/` provides economy interfaces and the Vault adapter; `Core/text/Language.java` loads translations; `Core/menu/DialogMenus.java` builds native menus through the platform backend.

`tools/tests/server/run_standalone.py` checks isolated startup, gameplay and restart recovery. Its `--server-dir` fixture needs Purpur 26.2 named `purpur-2622.jar`, prepared libraries/cache and an already accepted EULA. Use `--maven-repo` for a custom dependency cache (default `~/.m2/repository`). Optional CraftEngine arguments enable resource-model checks. `run_soak.py` checks repeated gameplay and entity cleanup. Keep receipts and logs in local build outputs.

`tools/tests/client/run_probe.py <minecraft-home>` uses an installed official client parser to check model loading and card facing. It defaults to 26.2; select another installed client with `--version`.

Native head export: `python tools/native_heads/build-native-card-heads.py --output target/native-heads`; Color Eight: `python tools/native_heads/build-color-eight-heads.py --output target/color-eight-heads`. Only `generate-native-card-heads.py` contacts MineSkin, and only when explicitly run with a local `--api-key-file`; it is not part of normal builds or runtime.

Automated tests do not replace client acceptance. Check private hands from multiple seats and a spectator, pack switching and failed downloads, hover/click alignment, dice movement, sounds, restart recovery and frame-time performance in Minecraft.

### Editing native models

JSON files under `vanilla-models/` describe tables, pieces, dice, mahjong patterns and card backs with one format. `Core/render/model/` loads and validates definitions and calculates their transforms. Game Java classes select models and handle dynamic placement, animation, interaction and entity cleanup.

Each `blocks` entry contains `name`, `material`, `position` and `size`. `position` is the part's center and `size` gives its three dimensions. Optional `rotation` uses `[pitch, yaw, roll]` in degrees, composed in Y, Z, X order. Optional `brightness` ranges from 0 to 15; omission inherits the scene's brightness. `labels` describe fixed text that language files can override.

Tables use local block coordinates. Board pieces scale with cell spacing. Mahjong patterns scale X and Y to the tile face while retaining their depth layers; use `roll` for rotation within the pattern plane. Index aliases can share a geometry file, so check all references before editing it.

`shared/cards/head_textures.json` and `tabletop/color_eight/head_textures.json` hold signed native card textures and are separate from the geometry index. Use `tools/native_heads/` to regenerate those faces.

After changing bundled native data, follow the full [build](#build) and reinstall the JAR. Client resource-pack models remain separately editable under `resource-pack/assets/`. `reload-pack` does not reload native geometry bundled in the JAR.

### Editing the resource pack

Edit model JSONs under `resource-pack/assets/3dgames/models/item/`, item definitions under `items/`, images under `textures/item/` and OGG samples under `sounds/`. Sound events are in `assets/3dgames/sounds.json`. To add an item, match its definition path to CraftEngine's `item_model` and its `model.model` to the model path. Keep the logical item ID in the CraftEngine registration and `CraftEngineModels.IDS` consistent. Run the packager and tests after editing, then compile and ship the matching JAR and ZIP together. Packing does not redraw, resize or transcode any source file.

Asset filenames describe their game, color, suit, face or part: `poker_spades_ace`, `color_eight_card_blue_2` and `mahjong_characters_1`. Item definitions and model files share the same basename. Stable logical IDs are mapped to these filenames by CraftEngine's `item_model` registration; the packager uses that registration as its index. Renaming a client file updates its path references and registration while preserving logical IDs, native model IDs and gameplay code.

After editing the source defaults, follow the full [build](#build) sequence. Packaging creates `target/3DGames-resource-pack.zip` and updates its checksum; Maven then tests and embeds both in the plugin. Servers using unified or local resources edit their server resource folder and run `/3dgames reload-pack` for routine asset changes. External hosting still uses the ZIP matching the JAR. Editing an existing PNG does not require changing CraftEngine registrations.

| Directory or file | How to customize it |
| --- | --- |
| `assets/`, `pack.mcmeta` | Edit textures, models, item definitions, sounds and pack metadata; update references when renaming or moving files |
| `craftengine/` | Keep logical item IDs and client resource paths aligned; copy registration changes to the server's CraftEngine configuration |
| `originals/tabletop/` | Tabletop artwork, Mahjong recordings and Color Eight native card sources |
| `originals/shared/` | Shared poker artwork, native poker cards and common gameplay/menu recordings |
| `originals/tabletop/native-cards/`, `originals/shared/native-cards/` | Native head-card artwork; PNG edits also require regenerating signed head textures and compiling the plugin, as ordinary resource-pack packaging does not update heads |
| `licenses/`, `sources.json` | Attribution, origins and checksum records; keep them accurate when replacing materials |

CraftEngine item registrations are split into `craftengine/resources/3dgames/configuration/tabletop/items.yml` and `shared/items.yml`. Their logical IDs and client model paths remain stable. New installations use these categories; the installer checks existing configuration files, preserves custom definitions and adds only missing IDs to avoid duplicate registrations.

Original filenames describe their content, such as `mahjong_characters_1.png`, `color_eight_blue_draw_one.png`, `poker_spades_ace.png` and `wood_place_1.ogg`. The head exporter maps these names to the existing face IDs and skin cache hashes. `sources.json` retains the original source links, hashes and license notices; `originals/shared/sounds/sound_events.json` lists the audio samples. Editing originals does not automatically update the finished files under `assets/`.

JSON files use two-space indentation for direct editing.

Image names identify the game and part, for example `poker_spades_9_face.png`, `color_eight_yellow_6_face.png`, `xiangqi_red_pawn_face.png` and `mahjong_table_cloth.png`. `top`/`bottom` identify upper and lower surfaces, `front`/`rear` distinguish face orientations, and `shared_` marks textures reused by multiple models.

Under `textures/item/`, Tabletop images live in `tabletop/<game>/`, and shared images in `shared/`. Tabletop game directories include `mahjong/`, `xiangqi/`, `chess/`, `connect_four/`, `gomoku/`, `go/`, `reversi/`, `checkers/` (Chinese Checkers), `draughts/`, `ludo/`, `color_eight/`, `doudizhu/`, `liars_bar/`, `texas_holdem/` and `yacht/`. Shared images are stored once:

| Shared directory | Contents |
| --- | --- |
| `shared/materials/` | Basic wood, card body and concrete textures |
| `shared/playing_cards/` | Card faces and backs used by the playing-card games |
| `shared/table_parts/` | Table bottoms and pedestal textures used by multiple tables |
| `shared/pieces/` | Go/Gomoku stones and gold decorations used by multiple board games |
| `shared/dice/` | Six face textures for the die shared by Ludo and Yacht Dice |

Models and item definitions use the same `tabletop/` and `shared/` categories under `models/item/` and `items/`. Game-specific files sit under their category and game name. Shared playing cards live in `shared/playing_cards/`, Go/Gomoku stones in `shared/pieces/`, and the Ludo/Yacht die in `shared/dice/`. For example, `items/tabletop/mahjong/mahjong_characters_1.json` has the client ID `3dgames:tabletop/mahjong/mahjong_characters_1`, referenced by CraftEngine's `item_model`. Its `model.model` points to `3dgames:item/tabletop/mahjong/mahjong_characters_1`. Java code and CraftEngine's custom item keys retain the logical ID `3dgames:mahjong_m1`. Sound events are registered in `assets/3dgames/sounds.json`. Existing custom packs and CraftEngine registrations must use matching client paths when adopting this layout.

Resource paths, CraftEngine item keys, sounds, world entity tags, player preferences and native geometry references all use the lowercase `3dgames` namespace. The displayed plugin name remains `3DGames`.

Playing-card artwork is stored in `textures/item/shared/playing_cards/`. The 55 rounded Tabletop card models, including both jokers, live in `models/item/shared/playing_cards/`; item definitions follow the same paths under `items/`.
