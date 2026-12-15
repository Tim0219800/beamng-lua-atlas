# Changements de l'API Lua : 0.40.5 → 0.41.0

Page générée par `outils/comparer.py` à partir des extractions statiques des deux versions et des relevés C++ en jeu.
Une **rupture** (fonction ou module retiré, paramètres modifiés) peut casser un mod. Vérifier un mod : `python -I outils/verifier_mod.py <mod> --version 0.41.0`.

| | Ajouts | Retraits | Modifiés |
|---|---|---|---|
| Modules | 0 | 2 | 0 déplacés |
| Fonctions et champs | 1 | 0 | 2 signatures |
| Hooks | 0 | 0 | |
| Classes C++ | 0 | 0 | 0 |
| Modules C++ | 0 | 0 | 0 |

## Ruptures

### Modules retirés

- `ge/extensions/core/ropeVisualTest.lua` (GE, `core_ropeVisualTest`) : 4 éléments
- `ge/extensions/util/vehicleRopeDebug.lua` (GE, `util_vehicleRopeDebug`) : 1 éléments

### Fonctions retirées ou modifiées

| Module | Changement | Élément |
|---|---|---|
| [`ge/extensions/core/couplerCameraModifier.lua`](ge/extensions/core/couplerCameraModifier.md) | paramètres | `checkForTrailer(objId1_, objId2_)` → `(objId1_, objId2_, nodeId, obj2nodeId)` |
| [`ge/extensions/core/couplerCameraModifier.lua`](ge/extensions/core/couplerCameraModifier.md) | paramètres | `onCouplerAttached(objId1_, objId2_)` → `(objId1_, objId2_, nodeId, obj2nodeId)` |

## Nouveautés

### Fonctions et champs ajoutés

| Module | Ajouts |
|---|---|
| [`ge/extensions/ui/visibility.lua`](ge/extensions/ui/visibility.md) | `onClientEndMission()` |

