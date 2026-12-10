# IINACT — CN build

Based on upstream **9a84a3e** (2.10.4.0) plus the CN-specific changes below.

## 1. cactbot memory reader updated for 7.x

`OverlayPlugin.Core/MemoryProcessors/FFXIVProcessCn.cs` is cactbot's 7.x implementation, adapted to
the TinyIoC container and literal logging used here. Upstream still ships the FFXIV **5.3** version:

* all three signatures (`kCharmapSignature`, `kInCombatSignature`, `kJobDataSignature`) match **0
  times** in the CN client's `ffxiv_dx11.exe`;
* its `EntityMemory` offsets are 5.3-era (`id@0x74` vs `0x78`, `pos_x@0xA0` vs `0xB0`, ...).

The cactbot signatures each match exactly once in the CN 2026.11.25 client.

## 2. `cnVersion` 6.2 -> 7.5

`OverlayPlugin.Core/MemoryProcessors/FFXIVMemory.cs`: lets the versioned memory candidates start at
the 7.x layouts instead of 6.2.

## 3. Region / opcode table — do NOT "fix" this

Machina logs `Using FFXIV Opcodes for game region Global` on the CN client because
`DataManager.Language.ToString()` never equals `"ChineseSimplified"` there. That is expected and
correct: the CN `FFXIV_ACT_Plugin` build resolves opcodes itself, and forcing `GameRegion.Chinese`
(machina's `Chinese.txt` is a stale 7.56 table) makes damage parsing stop entirely — verified
2026-12-06/08 on the live client. Same for `DataCollectionSettings.RegionID`: keep `Region.Global`.

Do not re-apply the "pin the region" change. If DPS disappears after a patch, the first things to
check are the cactbot signatures above and whether `IINACT/IINACT.json`'s `ApplicableVersion`
matches the new game version (Dalamud refuses to load a plugin whose ApplicableVersion is older).

## Not changed

`FetchDependencies` is upstream's: CN clients pull `FFXIV_ACT_Plugin.zip` from
`NewMoe-Technology/FFXIV_ACT_Plugin_CN` releases (e.g. `3.0.3.0-CN7.59`), whose
`Memory.Models.Global` layout matches what IINACT compiles against.

## Build

    dotnet build IINACT/IINACT.csproj -c Release -p:DalamudLibPath="%APPDATA%\XIVLauncherCN\addon\Hooks\dev\"

`NuGet.config` adds the goatcorp feed; credentials come from `%GITHUB_TOKEN%`.
## Upstream PR #169 (TTS updates)

Merged from `marzent/IINACT` PR #169 (`TTS updates`, by djc5166): SAPI voice selection
(`SapiVoice`), TTS volume, playback device, concurrent playback, and Google-TTS fallback under Wine.
The CN-specific changes above are unaffected; this only adds the voice picker in the IINACT window.