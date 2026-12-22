# Updating default bindings for a new Star Citizen patch

Runbook for refreshing SC Mapper's built-in default bindings when a new SC version ships.
Last done for 5.0.0 LIVE (build 5.0.205.33738) on 2026-12-21.

## 1. Check what version the PC has
On Federico's PC (HighCastle), read `D:\Program Files\RSI\StarCitizen\LIVE\build_manifest.id`.
It holds the branch, build number and date. The public StarCitizenDiff mirror often lags behind, so
the PC install is the source of truth.

Note: `LIVE\user\client\0\Profiles\default` holds only the player's own changes, not the defaults.
The defaults live inside `LIVE\Data.p4k`.

## 2. Extract the four source files from Data.p4k
Use the local read-only control catalog reader or an existing StarSource extraction for this exact build. Decode both CryXmlB files.

| File in Data.p4k | Save as |
| --- | --- |
| `Data/Libs/Config/defaultProfile.xml` | `data/game/defaultProfile.xml` |
| `Data/Libs/Config/keybinding_localization.xml` | `data/game/keybinding_localization.xml` |
| `Data/Localization/english/global.ini` | `data/game/global.ini` |
| `build_manifest.id` (from LIVE folder) | `data/game/build_manifest.json` |

The two XML files are binary CryXML inside the p4k and must be converted to text XML
(unforge, or StarBreaker). The unforge converter can leave a stray `<![CDATA[/>` fragment;
our parser tolerates it, and `build-defaults` cleans it.


## 3. Update the repo
On a branch / worktree:
1. Replace the four files in `data/game/`.
2. Update the version text and build number: `README.md`, `docs/technical-notes.md`,
   the source comments, `scripts/unit.ts` and any UI text.
   Search for the previous patch and build numbers, then check the generated metadata against the manifest.
3. `npm run data` to rebuild defaults (`global.ini` may be trimmed to just the keys `build-defaults.mjs` looks up, to keep the repo small).
4. Compare action counts against the previous version; nothing should disappear without reason.

## 4. Check and ship
```
npx tsc -b --noEmit
npm run test:unit
npm run build
```
After separate production approval, verify the editor on both domains shows the correct LIVE build and accepts an older XML export.

## Fallback
If `data/game/` is missing, `ensure-data.mjs` uses the pinned StarCitizenDiff mirror;
`SC_DATA_REF=<commit> npm run data:fetch` picks a different revision.
