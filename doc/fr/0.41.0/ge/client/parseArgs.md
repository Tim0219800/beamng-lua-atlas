# `parseArgs`

*Fichier : `lua/ge/client/parseArgs.lua` · VM : Game Engine (GE) · 142 lignes · BeamNG.drive 0.41.0 (buildbot 332972 on GitLab)*

**Accès :** globale `parseArgs`

Analyse les arguments de la ligne de commande du jeu ($Game::argc / $Game::argv0…) et applique ou mémorise les options reconnues. Utile pour lancer BeamNG avec -level, -vehicle, -lua, -luafile, etc.

## Exemple

```lua
-- ligne de commande : BeamNG.drive.exe -level gridmap_v2 -vehicle pickup -vehicleConfig "pickup/myConfig.pc" -lua "print('salut')"
```

## Remarques

- Options gérées : -log <0|1|2> (le mode reçu est décalé de +4 sauf si 0), -cefdev, -fullscreen, -windowed, -vehicleConfig, -vehicle ($beamngVehicleArgs), -useDefaultPc, -translationScrambleDebug, -luafile (require), -lua (LuaExecuteQueueString), -onLevelLoad_ext, -level ($levelToLoad), -tcom / -tcom-capture (charge tech/techCore ; -tcom ouvre aussi le serveur), -levelOffset x y z (server.setLevelOffset), -enableAiRecordingForMissions.
- -worldeditor est obsolète : seule une erreur est journalisée (utiliser -worldEditor).
- Les options simples sont stockées dans M.args (vehicleConfig, useDefaultPc, translationScrambleDebug, enableAiRecordingForMissions) ; les autres passent par VariableRegistry ou par des fonctions du moteur.
- Bug : dans la boucle for, « i = i + 1 » ne saute pas réellement l'argument suivant en Lua (la variable de boucle est locale à chaque itération) ; la valeur consommée est donc relue comme argument ensuite, sans effet tant qu'elle ne ressemble pas à une option.
- Les fonctions locales pushFront/pushBack/popFront ne sont pas utilisées.
- Bug en 0.41 : -windowed et -fullscreen appellent setFullScreen, une globale qui n'existe plus ; le jeu plante au démarrage.

## Fonctions

| Fonction | Description | Ligne |
|---|---|---|
| `parseArgs.defaultParseArgs()` | Réinitialise M.args puis parcourt tous les arguments de la ligne de commande et applique chaque option reconnue. *(interne)* | 29 |

## Champs

| Champ | Type | Description |
|---|---|---|
| `args` | table | Résultat de l'analyse : clés vehicleConfig (string), useDefaultPc, translationScrambleDebug, enableAiRecordingForMissions (booléens). Remise à {} à chaque appel de defaultParseArgs. |

**Charge les extensions :** `tech/techCore`

---
*tim19Atlas (Tim0219800) — dérivé du code Lua de BeamNG GmbH (bCDDL 1.1, voir LICENSE). Source : `lua/ge/client/parseArgs.lua`.*
