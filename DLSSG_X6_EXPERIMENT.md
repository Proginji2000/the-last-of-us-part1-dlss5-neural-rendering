# The Last of Us Part I — DLSSG x6 via OptiScaler (Experimental Research)

> Status: **validated as a separate experiment from DLSS 5 Neural Rendering**.
>
> This branch records a successful experiment that forced NVIDIA DLSS Frame Generation / Multi Frame Generation up to **x6** in *The Last of Us Part I* by using the game's FSR 3.1 FG path as input and a private Streamline 2.12 + real DLSSG path as output.
>
> This is **not** the same pipeline as the repository's DLSS 5 Neural Rendering guide. It is kept on a dedicated research branch so the two experiments are not conflated.

## Scope

The objective was to determine whether TLOU Part I could use NVIDIA DLSSG/MFG x2–x6 even though the game ships with an old Streamline 1.4.7 integration.

Test machine / observed environment:

- GPU: NVIDIA GeForce RTX 5080
- Resolution: 3440×1440
- Game executable: `tlou-i.exe` 1.1.4.0
- Native game Streamline: 1.4.7
- Native game DLSS SR: 3.1.2 initially
- OptiScaler Nightly base commit: `da70e61e1542a0b99adcb24168ff941e42109567`
- Streamline private stack: 2.12.0
- `nvngx_dlssg.dll`: 310.7.0
- Later DLSS SR test: `nvngx_dlss.dll` 310.7.0

## Why the stock path did not work

The game ships Streamline 1.4.7. Modern MFG control requires a newer Streamline path, and simply replacing the game's root Streamline stack with newer DLLs caused startup crashes.

A full Streamline 2.12 replacement in the game folder was therefore rejected.

The working approach was instead:

```text
TLOU FSR 3.1 FG input
        ↓
OptiScaler Nightly
        ↓
private Streamline 2.12
        ↓
real NVIDIA DLSSG 310.7
        ↓
MFG x2 / x3 / x4 / x5 / x6
```

The game's root `sl.common.dll` 1.4.7 had to be disabled while testing this route. The remaining native 1.4.7 DLLs were left in place.

## Critical OptiScaler patch

The initial private Streamline/DLSSG route still failed because Reflex was configured inconsistently when `UseGamesReflexMarkers=false`.

The tested patch changes:

```cpp
reflexConst.useMarkersToOptimize = ReflexHooks::gameIsSendingMarkers();
```

to:

```cpp
reflexConst.useMarkersToOptimize =
    Config::Instance()->FGDLSSGUseGamesReflexMarkers.value_or_default() &&
    ReflexHooks::gameIsSendingMarkers();
```

Local source branch / commit used during the experiment:

```text
branch: tlou-x6-functional
commit: c417ac0c
message: TLOU: respect UseGamesReflexMarkers for DLSSG Reflex
```

A standalone patch is included in `patches/optiscaler-tlou-dlssg-reflex-markers.patch`.

## Working x6 configuration

Key OptiScaler values:

```ini
[FrameGen]
Enabled = true
FGInput = fsrfg
FGOutput = dlssg
FGNvngxReplacement = None

[DLSSG]
InterpolationCount = 5
UseGamesReflexMarkers = false
ForceDMFG = false
```

Game-side settings used for the successful fixed-MFG tests:

```text
Upscaling / FG source: AMD FSR 3.1
Frame Generation: ON
V-Sync: OFF
FPS limit: unlocked
```

The root native file was neutralized:

```text
sl.common.dll
→ sl.common.dll.TLOU_SL1_OFF
```

and the private Streamline folder contained:

```text
OptiScaler\streamline\sl.common.dll      2.12.0
OptiScaler\streamline\sl.dlss_g.dll      2.12.0
OptiScaler\streamline\sl.interposer.dll  2.12.0
OptiScaler\streamline\sl.pcl.dll         2.12.0
OptiScaler\streamline\sl.reflex.dll      2.12.0
OptiScaler\streamline\nvngx_dlssg.dll    310.7.0
```

## How x6 was validated

The OptiScaler menu showing `6X` was not considered sufficient proof.

The decisive validation used the debug log and counted `LocalPresent` events between source `FGHooks::hkFGPresent` events.

For fixed x6:

```text
InterpolationCount = 5
Max supported interpolations = 5
```

A steady-state sample produced:

```text
LocalPresents Count
------------- -----
6             120

Moyenne steady-state : 6.000
```

This means one source frame resulted in six presents: one real frame plus five generated frames.

Earlier validation also showed 300/300 source frames at six presents per source frame.

## DLSS SR 310.7 + Latest preset

The original game `nvngx_dlss.dll` 3.1.2 was later replaced for testing with the production NVIDIA 310.7.0 library from the Streamline 2.12 package.

Observed values:

```text
DLSS v310.7.0 loaded
_CreateFeature result: NVSDK_NGX_Result_Success
```

The `Latest` render-preset sentinel was also accepted:

```text
RenderPresetForAll = 16777215
```

and all DLSS quality presets were overridden with the same value.

The x6 steady state remained:

```text
120 / 120 frames = 6 LocalPresent
average = 6.000
```

Preset K (`11`) was also tested successfully with the same x6 steady-state result.

## Known UI quirk

On the unusual FSR-FG-input → DLSSG-output route, the OptiScaler menu could continue to display:

```text
Current DLSSG state: OFF
```

even while the log proved that DLSSG dispatches and six presents per source frame were occurring.

For this experiment, the `LocalPresent` distribution was treated as authoritative evidence rather than that UI status field.

## Reflex caveat

Even after the patch, a small number of transient errors could occur:

```text
eDLSSGStatusFailReflexNotDetectedAtRuntime
```

A representative successful run had one such error while still ending with 120/120 steady-state frames at x6.

Therefore the state was classified as:

```text
FUNCTIONAL x6
```

rather than perfectly clean Reflex integration.

## Dynamic MFG test

Dynamic MFG was tested with:

```ini
ForceDMFG = true
FramerateTargetDMFG = 230
```

On this custom FSR→DLSSG path it did **not** behave as desired. Instead of converging around 230 FPS, observed output could fall to roughly 130–140 FPS.

Conclusion: Dynamic MFG was not considered reliable on this integration and fixed multipliers were preferred.

## Fixed x3 and frame-cap observations

`InterpolationCount = 2` corresponds to fixed x3.

A test incorrectly trying to cap the base frame rate at ~76.67 FPS caused the whole chain to run at roughly 77 FPS and felt very slow.

Using the OptiScaler frame cap directly near the desired final VRR range worked much better. A fixed x3 test around a 224 FPS cap showed approximately 225 FPS output on a 240 Hz display.

This was an ergonomics experiment, not a new universal recommendation.

## Image-quality artifact observed

A visible RGB/chromatic halo or shimmer appeared around high-contrast edges in some configurations.

The strongest practical finding was that reducing the game's sharpening from an aggressive value around 100 to roughly 20 dramatically reduced the artifact. Stacking game sharpening and OptiScaler RCAS/sharpening was therefore avoided during later testing.

## Backups created during the lab

Examples of important local snapshots created during testing:

```text
TLOU_DLSSG_X6_FUNCTIONAL_20260906-100444
TLOU_DLSS3107_LATEST_X6_20260906-113854
TLOU_FULL_MODDED_STATE_BEFORE_ROLLBACK_20260906-131729
```

The source experiment was also tagged locally:

```text
tlou-dlssg-x6-functional-v1
```

## Full vanilla rollback performed successfully

At the end of the experiment the modded state was archived, not deleted, and the game was returned to its original DLL baseline.

Final audit after rollback:

```text
dxgi.dll OptiScaler : False
OptiScaler.ini      : False
OptiScaler folder   : False
version.dll active  : False
sl.common.dll active: True
sl.common.dll OFF   : False
```

Native DLL versions after rollback:

```text
sl.common.dll       1.4.7.0
sl.dlss.dll         1.4.7.0
sl.interposer.dll   1.4.7.0
sl.nis.dll          1.4.7.0
nvngx_dlss.dll      3.1.2.0
```

All audited native DLL signatures were valid.

Original DLSS 3.1.2 SHA-256 restored:

```text
AE90AD61F885DCC7E3E905FFFBA38B48924AAC835D73F81F018DA5C33A141A16
```

The complete modded state was retained locally under:

```text
C:\Games\TLOU_MFG_LAB_BACKUPS\TLOU_FULL_MODDED_STATE_BEFORE_ROLLBACK_20260906-131729
```

## Important distinction from DLSS 5 Neural Rendering

This x6 work should not be described as proving that DLSS 5 Neural Rendering and DLSSG x6 are simultaneously active.

What was proven in this branch is:

```text
TLOU
+ OptiScaler custom patch
+ DLSS SR 310.7
+ private Streamline 2.12
+ real DLSSG 310.7
+ fixed MFG x6
```

The repository's `main` branch documents a different experiment involving RenoDX / DLSS 5 Neural Rendering.

A future experiment may attempt to combine both pipelines, but that combination requires separate validation.

## Redistribution / licensing

This branch intentionally contains documentation and a tiny source patch only. It does **not** redistribute NVIDIA, OptiScaler, Streamline, ReShade, RenoDX, Naughty Dog, or Sony binaries.
