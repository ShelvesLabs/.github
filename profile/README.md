# Shelves Labs

Shelves Labs builds plugins for the Steam gaming UI, a host to run them in, and SHPS, the plugin spec they share.

**Deck Shelves** turns the Steam Home screen into shelves you set up on the device, by hand or from rules. **ShelvesHub** loads plugins into the Steam client on SteamOS and macOS. **QuickLayer** (`quicklayer`) puts a few context cards, drawn from how you play, next to the Quick Access menu. **Glance** (`glance`) is a controller-friendly editor for the performance overlay (MangoHud, on SteamOS).

**SHPS** (ShelvesHub Plugin Spec) says how a plugin is packaged and distributed, and what it may ask of its host. Other plugin formats can run in the hub through format extensions, which the user installs.

## Repositories

| Repository | What it is |
|---|---|
| `shps` | The spec, with JSON schemas and examples |
| `host` | The contract between a host and its plugins |
| `formats` | The ports a format extension implements |
| `ui` | Optional design tokens, CSS and React primitives |
| `steam` | Finds the Steam client's own components so `ui` can use them outside the hub |
| `shps-core` | Rust building blocks for a multi-plugin host |
| `shelveshub` | The hub: its service, the runtime it injects into Steam, and the installers |
| `catalog` | The hub's signed default source |
| `plugin-sdk` | The `shps` command-line tool, to start, check, pack and sign plugins and catalogs |
| `plugin-template` | The smallest plugin that works, to start from |
| `dev-host` | A host simulator that runs in the browser |
| `examples` | Plugins, catalogs and a format extension to read and copy |
| `conformance` | Fixture plugins and the checks a host should pass |
| `deck-shelves` | Deck Shelves for ShelvesHub |
| `deck-shelves-core` | The code every edition of Deck Shelves shares |
| `deck-shelves-api` | The API other plugins use to extend Deck Shelves |
| `deck-shelves-host-ext` | Host pieces only Deck Shelves needs, kept out of the hub |
| `quicklayer` | QuickLayer: context cards next to the Quick Access menu, and session statistics |
| `glance` | Glance: an editor for the performance overlay, with layouts per overlay level |
| `mooring` | Mooring: games from other stores in the Steam library, each with the right button on its page |
| `folio` | Folio: Library tabs you control with the gamepad |
| `resolver` | The engine that turns a rule into a list of games |
| `shelveslabs.github.io` | The organization site and the developer guides |
| `.github` | This profile, the default community files and the shared workflows |

The `LICENSE` file in each repository is the one that counts.

## Community

Ask on [Discord](https://discord.gg/EChuVEDakk) or [r/DeckShelves](https://www.reddit.com/r/DeckShelves/). Bugs and feature requests go to the issue tracker of the project they concern. Security problems are reported privately; [SECURITY.md](https://github.com/shelveslabs/.github/blob/main/SECURITY.md) says how.

There is no plugin store. The hub installs from sources you choose, and we don't track installs.
