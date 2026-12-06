**English** · [Português (Brasil)](Getting-Started-pt-BR)

# Getting Started

## Install on OoT: overlay and independent mods

Use the **`sdk-v1.0.0`** files and release notes from the [Link-Span `sdk-v1.0.0` release](https://github.com/BaiterYamato/link-span/releases/tag/sdk-v1.0.0). Choose the overlay for **Shipwright 9.3.0 only**, not the author SDK ZIP. Verify your downloaded files against [`SHA256SUMS.txt`](https://github.com/BaiterYamato/link-span/releases/download/sdk-v1.0.0/SHA256SUMS.txt) (`7b888143fe844059c7b82b62c21f54dc011fdd4c1a8067b54c0f2fa31cc38a05`):

| Download | File | SHA-256 |
|---|---|---|
| OoT Overlay — Windows | [`LinkSpan-Shipwright-9.3.0-Upstream-ecd889c20-layout-25059b7c-Win64-overlay.zip`](https://github.com/BaiterYamato/link-span/releases/download/sdk-v1.0.0/LinkSpan-Shipwright-9.3.0-Upstream-ecd889c20-layout-25059b7c-Win64-overlay.zip) | `dc31a0eb6fc5d00118ba1e3b09cb9017d3c4942aa78972726cdb7ee5473e2a18` |
| OoT SDK | [`LinkSpan-OoT-SDK-sdk-v1.0.0-layout-25059b7c-Win64.zip`](https://github.com/BaiterYamato/link-span/releases/download/sdk-v1.0.0/LinkSpan-OoT-SDK-sdk-v1.0.0-layout-25059b7c-Win64.zip) | `2913cf0f03fe3c3862611e2883095d74eb4b9533d5939d8f86068c3d778739d7` |
| Mod Examples — ZIP | [`LinkSpan-Mod-Examples-sdk-v1.0.0-Win64.zip`](https://github.com/BaiterYamato/link-span/releases/download/sdk-v1.0.0/LinkSpan-Mod-Examples-sdk-v1.0.0-Win64.zip) | `675e1534a513bfcf840585e8b3484b2387cd46f342f9c7acd24b0269b9ae077e` |
| Source | [`LinkSpan-Source-sdk-v1.0.0.zip`](https://github.com/BaiterYamato/link-span/releases/download/sdk-v1.0.0/LinkSpan-Source-sdk-v1.0.0.zip) | `46bad234e7ece1434793fc7c1512fd57488a35f804dd6f1f535651ef79d1869e` |

Pinned `sdk-v1.0.0` source commits: `core` [`7c011df84756`](https://github.com/BaiterYamato/link-span/commit/7c011df847564dc594f984c69ad6e2e2657a686f), `host` [`4b01102e0173`](https://github.com/BaiterYamato/Shipwright/commit/4b01102e017397a95396fa1060d94ad929b579f1), `examples` [`4a89e857cb42`](https://github.com/BaiterYamato/link-span-examples/commit/4a89e857cb429a4ca458112a59d4cc7c15403672).

1. Extract official Shipwright 9.3.0 (`SoH-Dewey-Alpha-Win64.zip`) into a new, short path, such as `C:\Games\SoH`. Use Shipwright's normal extraction flow to generate `oot.o2r` from your own game ROM. Run the game once, then close it.
2. Back up the whole game folder. At minimum keep `Save/`, `shipofharkinian.json`, `mods/`, `soh.exe`, `soh.o2r` and `soh.symbols`.
3. Extract `LinkSpan-Shipwright-9.3.0-Upstream-ecd889c20-layout-25059b7c-Win64-overlay.zip` into the game root. Replace **`soh.exe`, `soh.o2r` and `soh.symbols` together**.
4. Extract the **Mod Examples — ZIP** download outside the game folder and choose packages from `release-mods/`, `lua-oot/` or `native-oot/`. Put only the selected ZIP/.shipmod packages in `mods/`, without extracting those packages. `diagnostics/` contains deliberate crash tests; `lua-mm/` contains MM-only examples. Start `soh.exe` and inspect `logs/Ship of Harkinian.log` for loaded or rejected mods.

```text
SoH/
├── soh.exe
├── soh.o2r
├── soh.symbols
├── oot.o2r              # generated locally by the player
├── Save/
├── logs/
└── mods/               # selected mod packages or development folders
```

The `sdk-v1.0.0` Mod Examples ZIP includes, in `release-mods/`, the **14 verified mods** for SDK 1.0.0 (`api = ">=1.0.0 <2.0.0"`, portable layout `25059b7c`): 13 `engine = "upstream"` mods (Detached Leaves, Fairy Light Color, Fly Camera, FogreMaster, Hat Physics, Hyrule Field Dynamic Vegetation, Impact Decals, LabPBR Kokiri Pilot, Persistent Debris, Policroma, Shaderpack Examples, Water Ripple and World Weather) plus `LinkSpan-NEI 0.3.26` (`engine = "extended"`). `README.txt` and `CATALOG.json` describe the rest of the ZIP; the author SDK is a separate download. Install only what you want; with `mods/` empty or only `upstream` mods loaded, the host stays on the upstream Shipwright 9.3.0 engine.

Older RC10 mods (such as Unbound Framework, Dynamic Movement Remake, Mic Ocarina, Wind Waker Style and Shovel Demo) are outside the `sdk-v1.0.0` cut and will be ported in a follow-up release.

From NEI 0.3.24 on, the NEI assets (models, icons, textures and item names) travel inside the `LinkSpan-NEI-*.shipmod` package, in its `assets/` folder. There is nothing to generate or copy: put the package in `mods/` and the NEI coremod mounts them from it. A few textures that are exact copies of the game's own are not in the package; the models read them from your own `oot.o2r` / `mm.o2r`. The `nei-assets/` folder beside the game is only a fallback, used when the package carries no core assets. Older NEI packages (before 0.3.24, such as the 0.3.23 in RC8) still depend on a locally generated `nei-assets/nei-assets-core.o2r`; without it, only Roc's Feather and Roc's Cape are available. Without the core, 0.3.24 behaves the same way.

## MM and the launcher

MM needs a **Link-Span-enabled 2Ship2Harkinian host**. A normal upstream executable does not gain the loader by receiving a mod ZIP. Use the documented [host integration](https://github.com/BaiterYamato/link-span/blob/main/docs/host-integration.md) or [MM fork](https://github.com/BaiterYamato/2ship2harkinian). Generate `mm.o2r` through 2Ship's normal extraction flow, then put mods in `mods/` beside `2ship.exe` and inspect `logs/2 Ship 2 Harkinian.log`.

The OoT `sdk-v1.0.0` overlay is not an MM overlay (MM is outside the `sdk-v1.0.0` cut). For a dual-host installation, follow the [launcher guide](https://github.com/BaiterYamato/link-span/blob/main/docs/launcher.md). A packaged launcher uses `link-span.exe` and host folders `hosts/oot/` and `hosts/mm/`; it chooses the available game or offers a chooser when both are available. A mod declaring `requires_both_games = true` needs both games. See [Cross-World Assets](Cross-World-Assets) for sibling archives.

## Update or roll back

Close the game first. Move the old mod package outside `mods/`, then install the replacement; do not leave duplicate versions. Coming from RC10 or earlier, replace **all** mods: `sdk-v1.0.0` raises the API to **1.0.0** (`>=1.0.0 <2.0.0`), ABI **1.4** and portable layout id **`25059b7c`** (`25059b7ca99130c28e83f99f08db451a752ecee3d5a5bf0e2341b9ca18dc2ae1`), so RC10/RC9 packages do not load on it. NEI uses `host_layout_id` + `internal_access` + `patch-pins.json` (`20338ae784fc82e9e37828676e54c2cac5728c821f754f38afd12290cdfbec9d`) instead of executable-byte pinning alone.

To roll back, restore the backup: the three host files together, the previous mods, saves and configuration. A newer save or migrated `shipofharkinian.json` is not guaranteed to work with an older or official host.

No ROM or player-generated `oot.o2r`, `oot.otr` or `mm.o2r` is distributed. [Troubleshooting](Troubleshooting) covers recovery after a crash.
