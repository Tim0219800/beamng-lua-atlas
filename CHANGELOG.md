# Changelog

## 0.41.0-2 (2026-12-15)

- In-game C++ scan redone on 0.41.0.0 (West Coast USA, same map as the 0.40.5 scan): no C++ class, module or method added or removed. `cpp.md` and the `cpp/` stubs are now 0.41 data.
- The `PostFxSSSR` instance class was not met during the scan (effect off in a fresh profile) but its static class still exists; its methods are carried over from 0.40.5.
- Game bug found on the way: starting 0.41 with `-windowed` or `-fullscreen` crashes at startup. `lua/ge/client/parseArgs.lua` calls `setFullScreen`, which does not exist any more.

## 0.41.0-1 (2026-12-15)

Move to BeamNG.drive 0.41.0.0 (build 332972). 0.41 is mostly a content update: the Lua API barely moves.

API changes (full list in `doc/0.41.0/changements.md`):

- Breaking: `core_couplerCameraModifier.checkForTrailer` and `onCouplerAttached` now also take the two coupler node ids; only real towing couplers count.
- Removed modules: `core_ropeVisualTest`, `util_vehicleRopeDebug` (debug tools).
- New: `ui_visibility.onClientEndMission`, which shows the UI again when a level is left. No hook added or removed.

Behaviour changes without API change, described in the module notes:

- Hydraulics: pumps and accumulators publish their pressure in electrics in kPa (`<device>_accumulatorPressure`); cylinders estimate their chamber pressures (`<pump>_<cylinder>_pressure`). New jbeam keys: `accumulatorPressureElectricsName`, `pressureElectricsName`, `extendPressureElectricsName`, `contractPressureElectricsName`, `pressureSmoothing`.
- Levels with `"wip": true` in `info.json` get a WIP badge in the level selector.
- `gameplay_achievement`: the time/value mix-up noted in 0.40.5 is gone from the code.

Known limit: the in-game C++ scan has not been redone yet. `cpp.md` and the `cpp/` stubs come from 0.40.5 and say so.

Tools:

- `extraire.py` understands `const NAME = ...` and numbers such as `20_000` (BeamNG's extended LuaJIT syntax).
- `comparer.py` and `generer.py` detect a C++ scan taken from an older version: no C++ diff, and a warning on the page and in the stubs.

## 0.40.5-3 (2026-11-16)

English becomes the main language of the atlas; French stays available as the secondary language.

- All 2507 module descriptions translated into English (`descriptions/0.40.5/`); the French originals moved to `descriptions/fr/0.40.5/`.
- Documentation generated in both languages: English in `doc/0.40.5/` (site root), French in `doc/fr/0.40.5/` (site section "Français").
- Stubs: English comments in `stubs/0.40.5/` and `stubs-0.40.5.zip`; French comments in the new release asset `stubs-0.40.5-fr.zip`.
- `generer.py` takes `--lang en|fr` (default `en`); every fixed label of the pages and stubs is translated.
- `comparer.py` writes the changes page in both languages; `reporter_descriptions.py` carries both description trees over.
- New English guides: `NEW_VERSION.md`, `DESCRIPTION_GUIDELINES.md` (French versions kept: `NOUVELLE_VERSION.md`, `CONSIGNES_DESCRIPTIONS.md`).

## 0.40.5-2 (2026-11-13)

- Written descriptions (French) now cover all 2507 modules (was 560): every GE, common, vehicle and console file, including the flowgraph nodes, the editor tools, career, gameplay, UI router and bundled third-party libraries.
- New tools: `comparer.py` (API diff between versions, generates `changements.md`), `reporter_descriptions.py` (carries descriptions over, flags changed signatures),
  `verifier_mod.py` (mod checker), `bissecter.py` (mod bisection). Procedure for the next game version in `NOUVELLE_VERSION.md`.
- Generator: descriptions flagged `aVerifier` are shown as "⚠ À revérifier"; line breaks inside parameter/return descriptions no longer break the stubs.
- GitHub Actions upgraded to checkout/setup-python/setup-node v7 (Node 24) and Pages actions v5/v6; CI also checks that the tools compile.

## 0.40.5-1 (2026-11-13)

First release, for BeamNG.drive 0.40.5.0 (build 302427).

- Static extraction of the 2507 Lua files of the game: 13,585 exported functions, fields, classes, instance methods, 838 hooks.
- LuaLS `---@meta` stubs for every module (2509 files, syntax-checked).
- Written descriptions (French) for 560 modules: the whole vehicle layer, and the most used GE and common modules
  (`utils`, `mathlib`, `extensions`, jbeam, `ge/main`, `map`, `spawn`, `core_*`, `freeroam`, `scenario`, `render`, `mcp`).
- In-game scan of the C++ bindings: 103 instance classes (76 scene object types), 39 C++ modules with sub-modules,
  `obj` (`BeamObject`, 347 methods) in the vehicle VM.
- Game bugs found while reading the code are listed in each module's "Remarques" section; 69 exports pointing to undefined functions are flagged with ⚠.
