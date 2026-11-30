# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

RouteKeeper is a World of Warcraft addon for the **WoW Forever** client (`## Interface: 16001`, retail-style API): an in-game dungeon route editor, export/import strings, and a Run view that follows the route. Design decisions live in `docs/adr/` (0001-0005) and are referenced by number in file headers; read the relevant ADR before changing behaviour it covers.

## Commands

Run from the repo root (tests use relative paths):

- `luajit tests/run.lua` - unit tests for `Core/` (loads Core files + `tests/core_test.lua`). Exits non-zero on failure; prints only failures plus a pass/fail count. There is no single-test filter; tests are `test("name", fn)` calls, so temporarily comment others out or add a filter if needed.
- `luajit tests/smoke_test.lua` - loads every file the `.toc` lists, in order, against a stubbed game API (fake widgets, `fire(event, ...)`), then drives the editor, sharing and Run view. Passing it does not prove the real client behaves the same.
- `pwsh scripts/package.ps1` - builds `dist/RouteKeeper-<version>.zip` (Core, Game, Libs, Media, toc, README, LICENSE) and `dist/release.json` (WowUp metadata, flavor `forever`). Version comes from `## Version:` in `RouteKeeper.toc`; the script fails if a file listed in the .toc is missing. `dist/` is gitignored.
- `python tools/make_logo.py` - regenerates `Media/logo.png` (Pillow).

## Architecture

All files share the addon namespace via `local addonName, ns = ...`; each module assigns itself to `ns.<Name>`. **Load order is the .toc order** - a new file must be added to `RouteKeeper.toc` (and, if it is in `Core/`, to the file list in `tests/run.lua`).

- `Core/` - **pure Lua, no game API calls**, so it runs under LuaJIT in tests. Game state is passed in (e.g. `Progress` takes a `quests` object with `active/complete/turnedIn`; `Store.Rand` is injected into `Model.NewRoute/NewStep`). Keep it that way.
  - `Model` - Route/Step/Path/Marker shapes (documented at the top of the file, ADR 0003) and `Model.Validate`, which every route passes on import *and* on load. Field limits in `Model.LIMITS`.
  - `Serialize` (safe text format, never executes code) + `Codec` (`!RK1!` + LibDeflate + print-safe encoding, ADR 0005).
  - `Progress` - run progress from events, not position (ADR 0004). `Undo` - route snapshots for the editor. `Geometry`, `MapView` (zoom/pan), `MapTiles` (tile layout).
  - `Dungeons` - dungeon table; map art found by file path `Interface\WorldMap\<folder>\<folder><floor>_<tile>` because `C_Map` has no dungeon maps on Forever (ADR 0002). Per-dungeon `floors` lists, `ownArt` overrides (Wailing Caverns tiles in `Media/Maps/`), boss spots.
- `Game/` - everything touching the client: `Main` (events, `/rk` slash command), `Store` (SavedVariables), `Editor`, `Run`, `MapCanvas` (shared map drawing for Editor and Run), `MapArt`, `Share`, `Quests` (names fetched by quest ID, never stored), `Widgets` (`ns.W` helpers), `Skin`, `Report`, `Probe`.

Coordinates are 0..1 across the map picture from the top-left, with a floor number. A Step's `path` is the line *leading to* that step, so it moves with the step on reorder.

### Saved data

- `RouteKeeperDB` (account): `routes`, `settings` (defaults in `Store.DEFAULTS`), `lastRoute`, `dirty`, `broken` (routes that failed validation are set aside, never deleted), plus diagnostics `errors` and `report`.
- `RouteKeeperCharDB` (per character): run `progress`, `lastKill`.
- Routes have a random `id` and a `rev`; import of a known id with a higher rev offers an update.

### Debugging in-game

The player cannot copy chat, so diagnostics go to SavedVariables and are read from `WTF\Account\<account>\SavedVariables\RouteKeeper.lua` after `/reload`:
- Wrap script handlers in `W.Guard(fn)` - errors are stored in `RouteKeeperDB.errors` (last 20) and mentioned once in chat.
- `ns.Report` prints and stores to `RouteKeeperDB.report`; `/rk probe` writes a report of what the client offers for the current dungeon and map art.

Known client facts (probed, see ADRs 0002/0004): no player position inside dungeons, `C_Map.GetBestMapForUnit` is nil there, the Encounter Journal is empty; `ENCOUNTER_START/END` do fire (boss steps link by encounterID learned from kills, or by name). `GetInstanceInfo()`'s instance ID is the same every run, so a run resets after 30 minutes idle or on Reset.

## Conventions

- `Game/Skin.lua` is shared verbatim across the author's addons (DustOrGold, FieldGuide, OpenSpot, RouteKeeper, Warehouse, WhosHiring); keep the copies identical.
- Bundled libs in `Libs/` (LibStub, LibDeflate) are third-party; don't edit.
- Comments and UI text use plain, short sentences in the existing style.
