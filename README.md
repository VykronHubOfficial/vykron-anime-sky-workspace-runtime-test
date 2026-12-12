# Anime Sky · Vykron Hub · Workspace TEST010

Isolated integration of the approved 12-tab preview into the existing Anime Sky client. The source starts from `vykron-anime-sky-test`, commit `b33d979`. No production catalog, key records, official loader repository, or main runtime branch is changed.

## Repositories and entry point

- Private source: `VykronHubOfficial/vykron-anime-sky-workspace-test`, branch `main`.
- Public protected test runtime: `VykronHubOfficial/vykron-anime-sky-workspace-runtime-test`, branch `main`, containing no source history.
- Private distribution mirror: `VykronHubOfficial/script.lua`, branch `test/anime-sky-workspace-010`.
- Files: `AnimeSky.lua` and `AnimeSky-Workspace-Test.lua`.
- Test entry: `loadstring(game:HttpGet("https://raw.githubusercontent.com/VykronHubOfficial/vykron-anime-sky-workspace-runtime-test/main/AnimeSky-Workspace-Test.lua"))()`.

The existing `script.lua` repository is private; unauthenticated raw requests to it return 404. The separate public repository contains only the obfuscated guarded runtime, test loader and release notes, allowing the executor to download the test without exposing the private sources or credentials.

Launch inside Anime Sky with a valid Anime Sky key. The test adapter is generated from official loader revision `bb96ea1d76d8fcb49c37382a74ec815de371cd0b`. It performs the existing server authentication, game authorization and runtime-download permission checks first. Only then does its compile step substitute the protected TEST010 artifact. The runtime repeats the original valid-license, hub-ID and universe guard. Renewal, expiration and shutdown remain attached to the official controller. No token, key or admin secret is embedded in either distribution file.

The active link remains unchanged. Returning to the active loader restores the active interface. Test auto-execute should be turned off before changing channels.

## Tab mapping

| Tab | Existing system retained |
| --- | --- |
| Auto Farm | World/NPC selection, Fast Click, quest priority/fallback, current-island pets |
| Power Systems | Native island pet summons: Cursed Prison, Slayer Mask, Ninja Scroll, Light Fruit, Dragon Orb |
| Gacha | Weapon and bonus gachas, shared rarity goals and serial request queue |
| Equipment | Native best-equipment criterion, owned/unlocked inventory and assets |
| Upgrades | Individual shop rows, Buy +1, Auto Max, Rank Up, range, craft and timed shops |
| Progression | Actual Level Stats allocation order, Avatar Leveling and native progression catalog |
| Passives | Player, weapon and pet passive systems and native result filters |
| Pet Stats | Owned pet selection, supported stat locks and native grade filters |
| Gamemodes | Native catalogs; mode-group priority; separate entry, priority, Auto Leave and floor/wave for every Trial and Raid |
| Rewards | Claims, achievements and internally stored codes |
| Auto Delete | Independent pet/accessory/pet-accessory rarity checkboxes, existing protected-sale policy |
| Settings | Language, geometry, all six original themes, keybind, saves, session utilities and authenticated integration status |

No fake `Lock Luck` control, category-specific Equip Best remote, or invented progression endpoint is added. Where the preview simplified a game system, the existing native implementation owns the behavior. The real native asset catalog supplies navigation and item images; the browser preview's Lucide icons are not claimed as uploaded Roblox assets.

## Themes and layout

The existing IDs and color values are preserved: Original, Midnight Purple, Graphite, Mono Black, Silver Graphite and Emerald Cyan. Mono remains the default. Theme selections repaint the new workspace chrome, cards and navigation. Enabled/disabled green/red indications retain the existing library semantics.

Vertical has a left sidebar near 32% of the window width. Horizontal has a wrapped tab strip below the header and two content columns when space permits. The window keeps the previous 500×820 vertical and 900×620 horizontal defaults, viewport fitting, resize, restore icon and keyboard capture. The new interface offers only Vertical and Horizontal. A test profile containing Compact is interpreted as Vertical.

Trial/Raid group priority is evaluated first; difficulty priority is evaluated within its group. Selecting a new position moves that difficulty in the actual scheduler order without duplicate positions. Exit-floor values default to 15 and are independent for each native entry. Auto Leave starts off, preserving the previous behavior of no forced exit; enabling it applies the selected floor. Disabling it keeps the saved floor but writes zero into the scheduler's exit limit.

## Configuration isolation

- Runtime: `VykronHub/Tests/AnimeSky-Workspace010-<userId>.json`.
- Continuation loader: `VykronHub/Tests/Workspace010-Loader_<universeId>.luau`.
- Continuation helper: `VykronHub/Tests/Workspace010-AutoExecute_<universeId>.luau`.
- Continuation preference: `VykronHub/Tests/Workspace010-AutoSettings_<universeId>_<userId>.json`.

Existing production settings are not imported or overwritten. Fresh runtime automation selections start off. Native progression toggles still display the real game state. Official license-cache behavior is retained for normal authentication.

## Manual update

1. Edit `src/interface.luau`, `src/workspace-ui.luau`, or the owning native module. `src/ui-library.lua` is the standalone Anime Sky copy; do not confuse it with the separate modular repository's `src/` or archived `script.lua` sources.
2. Run `python tools/build.py`. Generated development output: `dist/AnimeSky-development.lua`. Guarded output: `dist/AnimeSky.lua`. Never distribute the development file.
3. Compile both outputs with `luau-compile --null`. Run every `tests/*.luau` with `luau`, and every `tests/*.py` with the Luau executable as its first argument.
4. Run the existing modular repository's `tools/ofuscar.py dist/AnimeSky.lua AnimeSky.lua --preset Weak`. Compile root `AnimeSky.lua` again. Preserve `-- STUDYHUB-LICENSED-1` and the embedded guard. Do not use Medium/Vmify.
5. Run `python tools/build-test-loader.py` to reproduce `TestLoader.lua` from the pinned official revision. A locally supplied verified copy is supported via `--official-loader <path>`. Compile the generated loader.
6. Copy root `AnimeSky.lua` to the public protected test runtime repository and the private distribution test branch. Copy `TestLoader.lua` as `AnimeSky-Workspace-Test.lua` to both. Verify SHA256 hashes and fetch both public raw URLs back after pushing. Never push the source repository's history or `dist/AnimeSky-development.lua` to the public runtime repository.
7. Verify an authenticated Anime Sky launch, entry/return for each available mode, native assets and the actual controls in both layouts. Check key expiration closes the test runtime. Check Auto Execute stays on the test channel after teleport.
8. Do not replace `main` or its server catalog until the user approves active publication.

`Arise.lua` is not built or changed by this project. The protected test branch must show no diff for that artifact against the distribution base. Production rollback requires no commit: stop the test and launch the existing official link. To roll back this test release, restore the previous test-branch commit and matching loader artifact together.

## Validation and outstanding checks

The unchanged baseline suites pass 79 policy/runtime checks. Added suites pass 44 geometry/priority checks, 12 mode-interface checks, 4 protected-license rejection checks and 4 authenticated test-loader/channel checks, plus cache-isolation assertions. An isolated Roblox UI-only smoke run passed 144 tab selections across all six palettes and both layouts; it issued no game actions and destroyed its own GUI afterward. The final development, guarded, protected and test-loader outputs compile.

The connected Roblox client was in Arise, not Anime Sky. Therefore full Anime Sky construction against current game modules, actual Trial/Raid entry/return, paid rolls, native purchases, sales, authenticated test-loader launch, expiration, disconnect recovery and test-channel continuation have not been exercised for TEST010. Studio was unavailable. Physical mobile layout and prolonged stability remain unverified. The protected client guard can be checked offline for rejection of missing, expired, wrong-hub and wrong-universe licenses.

No screenshot or preview result is proof that a new native endpoint exists. This release reorganizes the previously implemented controllers; it does not claim renewed live validation of every automation.
