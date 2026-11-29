# 3DGames · Resource packs

[Project home](../README.md) · [简体中文](resource-pack.zh-CN.md)

## Optional resource pack

For a fresh installation, place this plugin and CraftEngine's JARs in `plugins/` and start the server. Missing registration files and built-in item entries are installed under `plugins/CraftEngine/resources/3dgames/`, preserving existing custom entries. Tabletop assets join CraftEngine's unified pack and use its existing hosting. CraftEngine's default self-hosted `port: auto` shares the Minecraft game port; ordinary direct servers need no additional port 8137.

The default configuration is below. Existing explicit settings are preserved; restart after switching an older installation:

```yaml
rendering:
  mode: auto
  resource-pack:
    source: craftengine
```

Existing CraftEngine resources and hosting settings are preserved. Disabled hosting, Velocity/BungeeCord or special port mappings may require configuring a reachable address using CraftEngine's hosting guide. This plugin does not rewrite another plugin's network configuration.

Wait for a pack rebuild to finish before running other CraftEngine reload or generation commands.

On first use, bundled defaults are extracted into `plugins/3DGames/resource-pack/` and packaged as `plugins/3DGames/resource-pack.zip`, an input to the unified pack. Players download CraftEngine's complete generated pack. Plugin updates fill missing default files and preserve existing custom images.

**Routine asset changes need no compilation, Python, Maven or replacement JAR:**

1. Replace the image under the same name and path, such as `assets/3dgames/textures/item/tabletop/color_eight/color_eight_blue_2_face.png`, in the server's resource folder.
2. Run `/3dgames reload-pack` as an administrator or from the console.
3. The plugin validates assets in the background, rebuilds and publishes CraftEngine's unified pack, then requests it from online players who enabled tabletop resources. Invalid images or JSON retain the previous pack. Unchanged tabletop content is not resent. Rooms and player preferences are preserved. Use CraftEngine's own reload commands for changes to its other resources.

The source defaults to `craftengine`; a URL alone does not select external delivery. Choose `source: local` for standalone hosting, or `source: external` with the matching delivered ZIP's `url` to use an existing HTTP(S) host. External delivery uses the JAR's bundled checksum. Restart after changing the source.

Standalone `source: local` uses `local.bind-address`, `local.port` and `local.public-url`. It listens on `0.0.0.0:8137` by default; an empty public URL uses the player's connection hostname and download port. This hosting mode needs a reachable download port or an HTTP(S) reverse proxy forwarding `/3dgames/` to the standalone service.

The default `auto` detects CraftEngine at startup: enabled selects `mixed`, while absent or disabled selects `vanilla`. Existing explicit mode settings remain unchanged; set an older configuration to `auto` to opt in. Restart after installing or removing CraftEngine to detect it again.

`vanilla` needs neither CraftEngine nor the pack. `mixed` offers a per-player tabletop rendering switch and uses vanilla rendering while the pack is unavailable. Disabling it only removes this plugin's loading request; packs sent independently by CraftEngine or other plugins remain under their control. `resource-pack` requires successful pack loading and ready model registrations before play. These explicit modes remain available to override automatic selection. Game logic, new resource identifiers and native head textures still require a plugin update; this reload command handles client-pack textures, models and sounds.
