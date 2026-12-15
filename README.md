# tim19Atlas: BeamNG.drive Lua API atlas

*[Version française : README.fr.md](README.fr.md)* · **Browse online: https://tim0219800.github.io/beamng-lua-atlas/**

A detailed reference of the BeamNG.drive Lua API, plus LuaLS stubs for autocompletion in VS Code.
Everything is generated from the Lua code shipped with the game (read-only) and from an in-game scan of the C++ bindings.

**Game version covered: 0.41.0.0 (build 332972).** What changed: [0.40.5 → 0.41.0](doc/0.41.0/changements.md). The [0.40.5 pages](doc/0.40.5/index.md) are kept.

> ⚠ The C++ side (`cpp.md`, `stubs/0.41.0/cpp/`) still comes from the 0.40.5 in-game scan; it will be redone for 0.41.

> Unofficial project, not affiliated with or endorsed by BeamNG GmbH.
> The written descriptions are in **English** (main language) and **French** (`descriptions/fr/`, `doc/fr/`, `stubs-<version>-fr.zip`).

## What's inside

| Folder | Content |
|---|---|
| [`doc/0.41.0/index.md`](doc/0.41.0/index.md) | Entry point: every module, grouped by VM (vehicle, GE, common), with links |
| [`doc/0.41.0/hooks.md`](doc/0.41.0/hooks.md) | All 838 hooks: which modules fire them, which modules listen |
| [`doc/0.41.0/cpp.md`](doc/0.41.0/cpp.md) | C++ classes and modules exposed to Lua (`obj`, `be`, `Engine.*`, scene objects…) |
| `stubs/0.41.0/lua/...` | `---@meta` stubs for LuaLS, same tree as the game's `lua/` folder |
| `stubs/0.41.0/cpp/ge.lua`, `cpp/vehicle.lua` | Stubs for the C++ objects |
| [`doc/fr/0.41.0/index.md`](doc/fr/0.41.0/index.md) | The same documentation in French |
| `descriptions/0.41.0/`, `descriptions/fr/0.41.0/` | Hand-checked descriptions (JSON, English / French), merged by the generator |
| `donnees-0.41.0.zip` (release asset) | Raw data: static extraction and in-game scans, needed to regenerate |
| `outils/` | The tools: `extraire.py`, `generer.py`, `importer_releve.py`, `mod_releve/`, `comparer.py`, `reporter_descriptions.py`, `verifier_mod.py`, `bissecter.py` (see below) |
| [`NEW_VERSION.md`](NEW_VERSION.md) | Step-by-step procedure to move the atlas to a new game version |

### Coverage

| Layer | Modules with written descriptions (✍) | Documented functions |
|---|---|---|
| Vehicle | 242 / 242 | 1687 / 1688 |
| Common (GE + vehicle) | 188 / 188 | 1220 / 1220 |
| GE | 2058 / 2058 | 17623 / 17624 |
| Console | 17 / 17 | 20 / 23 |

All 2505 modules have a written description (✍): role, parameters, return values, pitfalls, and game bugs spotted while reading the code.
Only a handful of functions (5 out of 20,555) keep just their original comment.
Very large editor/UI files (groundCoverEditor, heroRoadEditor, layerStack…) are described from their exported API rather than line by line,
and flowgraph nodes describe their generic methods (`work`, `init`…) in a standard way.

C++ side (0.40.5 in-game scan): 103 instance classes in GE (including 76 scene object types such as `BeamNGVehicle` with 300 methods),
39 C++ modules with sub-modules (`Engine.Render`, `Engine.Audio`, `Engine.imgui`…), and `obj` (`BeamObject`, 347 methods) in the vehicle VM.

## Using the stubs in VS Code

1. Install the **Lua** extension (sumneko / LuaLS).
2. Download `stubs-0.41.0.zip` (English comments; `stubs-0.41.0-fr.zip` for French) from the [latest release](https://github.com/Tim0219800/beamng-lua-atlas/releases/latest) and unzip it, or clone this repository, for example to `C:/dev/tim19Atlas`.
3. At the root of your mod, create `.luarc.json`. For **vehicle** Lua:

```json
{
  "runtime.version": "LuaJIT",
  "workspace.library": [
    "C:/dev/tim19Atlas/stubs/0.41.0/lua/vehicle",
    "C:/dev/tim19Atlas/stubs/0.41.0/lua/common",
    "C:/dev/tim19Atlas/stubs/0.41.0/cpp/vehicle.lua"
  ],
  "runtime.path": ["?.lua", "?/init.lua"],
  "diagnostics.globals": ["obj", "v"]
}
```

For **GE** Lua, replace `lua/vehicle` with `lua/ge` and `cpp/vehicle.lua` with `cpp/ge.lua`.
Do not mix `ge` and `vehicle`: the two Lua VMs are separate in the game (a vehicle extension cannot see `core_vehicles`, for example).

## Regenerating for a new game version

Unzip `donnees-<version>.zip` from the release into `donnees/` first (it is not tracked in git).

```
python -I outils/extraire.py "<BeamNG.drive install folder>" donnees/<version>/statique.json
python -I outils/importer_releve.py <version>     # after a game session with the tim19_atlas mod
python -I outils/generer.py <version>              # English docs and stubs
python -I outils/generer.py <version> --lang fr    # French docs and stubs (doc/fr/, stubs/fr/)
```

In-game scan: copy `outils/mod_releve/` to `mods/unpacked/tim19_atlas/` in your BeamNG user folder, start the game and load a map with a vehicle.
Five seconds later it writes `atlas_dump/ge.json` and `atlas_dump/vehicle.json` in the user folder. It changes nothing in the game.
It can be run again from the GE console with `tim19Atlas_dump.run()`. Remove the mod afterwards.

## Reliability

- **Signatures, line numbers, hooks, dependencies**: extracted from the code, reliable.
- **Descriptions marked ✍**: written by reading the code; types are inferred. The source line is always given, check it when in doubt.
- **C++ classes**: exact names and methods from the running game. C++ parameters are not visible from Lua, so stubs declare them as `...`.
- **Game bugs**: several hundred inconsistencies found while reading the code are listed in each module's "Notes" section,
  and 69 exports pointing to undefined functions are flagged with ⚠. Only a few were checked by hand.

## Tools for modders

```
python -I outils/verifier_mod.py <mod.zip | folder> [...] [--version V]   # or: --mods-actifs
python -I outils/bissecter.py debut        # game closed; then "bon"/"mauvais" after each launch, "fin" to restore
python -I outils/comparer.py <old> <new>                                 # API diff between two game versions
python -I outils/reporter_descriptions.py <old> <new>                    # carry descriptions over to the new version
```

- **`verifier_mod.py`**: file conflicts between mods, game files replaced, calls to unknown or removed functions, missing extensions, hooks never fired. Changes nothing.
- **`bissecter.py`**: disables half of the active mods at each step to find the culprit; keeps a copy of `db.json` (`db.json.bak_bissection`).
- **`comparer.py`**: produces `doc/<version>/changements.md` and `doc/fr/<version>/changements.md` (breaking changes, additions, C++) and a JSON used by the checker.

## Roadmap

1. Redo the in-game C++ scan on 0.41.
2. Review and enrich descriptions of the very large editor files, and restore accents in part of the French flowgraph node descriptions.

## License

- `doc/`, `stubs/`, `descriptions/`, `donnees/`: derived from BeamNG GmbH Lua code, distributed under the
  **bCDDL 1.1** (BeamNG's license for its Lua code, copy in [`LICENSE`](LICENSE)). Contributor: Tim0219800.
- `outils/`: **MIT** ([`LICENSE-tools`](LICENSE-tools)).

BeamNG and BeamNG.drive are trademarks of BeamNG GmbH.
