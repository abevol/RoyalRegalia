# Royal Regalia

**English** | [简体中文](Readme.zh-CN.md)

[![Join Discord](https://img.shields.io/badge/Discord-Join%20Community-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/McKKWcfzGD) [![QQ Group 426165208](https://img.shields.io/badge/QQ%20Group-426165208-12B7F5?style=for-the-badge&logo=tencentqq&logoColor=white)](https://qm.qq.com/q/hs3bhC6kEg)

Diegetic pixel-art enhancement suite for **Kingdom Two Crowns**, supporting both `IL2CPP` and `Mono` versions of the game in single-player, local co-op, and online co-op.

- **Brand**: **Royal Regalia** / **君王御宝**
- **Distribution**: Closed-source signed binary packages only, distributed via `RoyalRegaliaSetup.exe` and standalone `.zip` archives.
- **Hot Reload & Auto Update**: In-game hot-reloadable modules with Ed25519 signature verification and SHA-256 integrity checks, self-updating `Bootstrap`/Core, and silent auto-install for newly added default modules.

## Preview

![Preview](preview.png)

## Installation & Verification

1. Download the installer for your platform (browse changelogs or standalone archives on the [Releases page](https://github.com/abevol/RoyalRegalia/releases)):
   - **Windows**: [**RoyalRegaliaSetup.exe**](https://github.com/abevol/RoyalRegalia/releases/latest/download/RoyalRegaliaSetup.exe) (double-click to open the visual manager)
   - **Linux x64**: [**RoyalRegaliaSetup-linux-x64**](https://github.com/abevol/RoyalRegalia/releases/latest/download/RoyalRegaliaSetup-linux-x64) (interactive terminal wizard + full CLI for desktop Linux, Steam Deck, and WSL):
     ```bash
     curl -fsSL https://github.com/abevol/RoyalRegalia/releases/latest/download/RoyalRegaliaSetup-linux-x64 -o RoyalRegaliaSetup-linux-x64 && chmod +x RoyalRegaliaSetup-linux-x64 && ./RoyalRegaliaSetup-linux-x64
     ```
     For native Linux builds, set Steam launch options to `./run_bepinex.sh %command%`.
2. Key capabilities:
   - Automatically locates your Steam installation of *Kingdom Two Crowns*.
   - Automatically detects `IL2CPP` vs `Mono`, deploys matching BepInEx 6 runtime files, and syncs module selections with the installed directory while automatically selecting newly introduced default modules (fresh installs select all feature modules by default; all except Cartography can be deselected as needed).
   - Migrates existing `KingdomMod.OverlayMap` configurations and fog-of-war saves automatically.
   - Verifies Ed25519 signatures and SHA-256 hashes of all installed components, with one-click repair and clean uninstall.

### CLI Automation Options

```text
RoyalRegaliaSetup.exe --install [--repair] [--offline] [--game-dir <path>] [--modules Cartography,SteedPlume,Stewardship,RoyalDice,Fellowship] [--mirror <url>]
RoyalRegaliaSetup.exe --verify [--game-dir <path>]
RoyalRegaliaSetup.exe --uninstall [--purge] [--remove-bepinex] [--game-dir <path>]
RoyalRegaliaSetup.exe --status [--game-dir <path>]
```

## Included Modules

### Cartography

Living ecological diorama overlay map featuring procedural biome sprites, day/night celestial astrolabe, swallowtail royal banner, bamboo stats slats, underfoot interactive callouts, guard-tree ribbons and chop protection for camps, merchant houses, and active boar/hippo dens, world-space health bars and respawn timer rings, deer herding directional indicators, portal proximity and spawn warnings, an in-game Royal Decree settings scroll (top-right wax seal), persistent fog-of-war saving, and optional vanilla fixes for the new-island tutorial lock, portal exit fade-out error, challenge island abandon errors (with an option to stay in the challenge/pause menu), and vanilla log noise cleanup.

- `M`: Toggle overlay map
- `Ctrl + F`: Toggle full map
- `Ctrl + F5` / `Ctrl + F8`: Quick reload / quick save

### Steed Plume

Directional auspicious-cloud pixel stamina plume beneath your mount, sculpted with traditional ruyi cloud curls, flowing twin tails, live stamina frontier dithering, well-fed golden undercloud sheen, and fatigue heartbeat crimson veins.

- `N`: Toggle steed plume

### Stewardship

Optional gameplay balance and convenience module covering tower upgrade costs, build times, progression shortcuts, coin bag capacity, hold-to-pay acceleration (supporting both repeated purchases and large coin payments, with an independent wharf-only toggle hidden while full hold-to-pay is enabled), hold-to-deposit treasury streaming (hold the pay button near the open banker or castle vault door to progressively stream coins straight into the treasury without ground drops or villager interception, while short taps still drop a single coin and a diegetic pixel crest tracks the session deposit count), and castle-level treasury daily interest cap scaling. Can be enabled or removed at any time via `RoyalRegaliaSetup.exe` or the in-game Royal Decree settings scroll.

### Royal Dice

Biome-adaptive tavern Farkle mini-game hosted by the Wandering Gambler just outside the right inner castle wall. Features full *Kingdom Come: Deliverance* Farkle scoring rules, 6 collectible Kingdom relic dice with inline `[-]`/`[+]` loadout steppers and click-to-cycle controls, 4 wager tiers with real gold coin fountains, Blood Moon 200% double stakes with guaranteed relic drops, persistent match records (wins, losses, net coins, streak, and best turn score), full keyboard and gamepad (Xbox / PlayStation / Switch) navigation with inline key badges and breathing focus frame, distinct Monarch vs Gambler turn visuals (symmetrical pixel crown & gambler portraits, gold/crimson score bars & locked rack, crimson rival die outlines, subtle octagonal felt rim vignette, Gambler-turn spectator footer bar, and non-blocking turn-switch ribbon), built-in guard against `G`-key split-screen prompt conflicts, synthesized low-latency tavern sound effects, trilingual voice lines (`en-US`, `ru-RU`, and three switchable `zh-CN` voices including standard male, standard female, and Northeast dialect), and an online five-board leaderboard (Net Gold, Best Turn, Best Streak, Wins, and 10+ match Win Rate across All-Time and Monthly seasons, backed by Ed25519 + HMAC dual-signed real-time match certification, server-seeded deterministic match replay, anti-cheat checks, and edge caching).

- `G` or hold `↓` near the stall: Open the dice table
- Table controls: Arrow keys / `WASD` (or D-pad / Left Stick) to navigate, `Enter` to confirm, `V` voice, `L` leaderboard, `H` rules, `Esc` back/leave; Lobby `1`–`4` tiers, `[-]`/`[+]` loadout step, `F` Fair Wood, `Space` start; Match `1`–`6` dice, `A` auto-select, `R` roll/hot dice, `Space` bank, `Backspace` clear selection

### Fellowship

Multiplayer lobby suite for playing with fellow mod users beyond your friends list. Host or browse public and password-protected rooms, search directly by 6-character room code, and track live room counts and online status from a bottom-left hanging pixel wooden signboard that adapts to biomes, day/night lighting, and winter snow (with a toggle built into the lobby panel).

- `F8`: Open or close the Fellowship lobby browser

## Auto-Update & Hot Reload

- On startup and in the background, the game checks the signed release manifest (with optional mirror fallback). Installed feature modules (Cartography, Steed Plume, Stewardship, Royal Dice, Fellowship) are downloaded, verified, and hot-reloaded seamlessly in-game without restarting.
- When future releases introduce new required or default-selected feature modules, they are silently downloaded, verified, and hot-loaded by default (respecting `AutoInstallNewModules`, explicit disables in `RoyalRegalia.cfg`, and optional modules deselected via `RoyalRegaliaSetup.exe`, without force-installing non-default optional balance modules). Updates to `Bootstrap` and `Core` are verified in the background, applied on the next game launch, and synced to `manifest.local.json` and `install-state.json`.
- Press `Ctrl + Shift + U` in-game at any time to trigger a manual update check.

## Configuration & Localization

Configuration files and custom overrides are stored under `Kingdom Two Crowns\BepInEx\config\RoyalRegalia\`:

- `BepInEx\config\RoyalRegalia.cfg`: Module toggles, automatic silent installation of new default modules (`AutoInstallNewModules`), and auto-update mirror settings.
- `Cartography.cfg`, `MarkerStyle.cfg`, `GuiStyle.*.cfg`: Map styling and layout configuration.
- `SteedPlume.cfg`, `Stewardship.cfg`, `RoyalDice.cfg` & `Fellowship.cfg`: Per-module options (including leaderboard toggle and optional custom display name in `RoyalDice.cfg`, plus lobby hotkey and wooden status widget toggle in `Fellowship.cfg`).
- `RoyalDiceProfile.dat`: Persistent relic dice collection, loadout, match records, and local leaderboard Ed25519 identity key (back up this file to keep your leaderboard identity across devices).
- **Built-in Localization**: English (`en-US`), Simplified Chinese (`zh-CN`), and Russian (`ru-RU`) are embedded inside the module without writing external language files. Switch languages via the in-game Royal Decree settings scroll or the `Language` option in `Cartography.cfg`.
