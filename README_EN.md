# In Falsus BepInEx 6.0.0-be.999 (IL2CPP metadata 108)

**Unofficial build**: compiled from the official BepInEx source to make BepInEx support the
IL2CPP metadata v108 used by In Falsus 1.0.8. Not an official BepInEx release.

- Upstream repository: <https://github.com/BepInEx/BepInEx>
- Upstream branch / commit: `master` @ `dbc82f05b8ea34833de5b6a723eb60dd8398e0b1` (corresponding to official bleeding edge `6.0.0-be.793`)
- Build ID: `6.0.0-be.999`
- License: LGPL-2.1 (see `LICENSE`; upstream copyright belongs to BepInEx Team and the other original authors)
- Changes diff: `108-changes.diff`

## What changed

Game 1.5.0 bumped the IL2CPP version of `global-metadata.dat` to **108**. The Cpp2IL bundled in official BepInEx 6.0.0-be.788/793
only supports up to `23-106` and reports on startup:

```
Unsupported metadata version found! We support 23-106, got 108
```

This build upgrades the related dependencies to versions that support v108:

| Dependency                                               | Original version          | This build                                                                         |
| -------------------------------------------------------- | ------------------------- | ---------------------------------------------------------------------------------- |
| `Il2CppInterop.Generator` / `HarmonySupport` / `Runtime` | 1.5.3                     | **1.6.0-ci.1191**                                                                  |
| `Cpp2IL.Core` / `LibCpp2IL`                              | 2022.1.0-development.1452 | **2022.1.0-pre-release.22** (Cpp2IL nightly run 46156842681)                        |
| `AssetRipper.CIL`                                        | 1.2.2.0                   | **1.3.2.0** (from the same nightly Cpp2IL package; referenced by the new Cpp2IL.Core) |

## Detailed changes

Three files differ from upstream `master` @ `dbc82f0` (see `108-changes.diff`). The remaining changes are build dependency replacements.
For Release builds, `Directory.Build.props` maps the source root to `/_/` and disables Source Link. Stack traces retain file names and line numbers without exposing local build paths.

### 1. Dependency version bump

File: `src/BepInEx-master/Runtimes/Unity/BepInEx.Unity.IL2CPP/BepInEx.Unity.IL2CPP.csproj`

| Package                        | Before  | After           |
| ------------------------------ | ------- | --------------- |
| `Il2CppInterop.Generator`      | `1.5.3` | `1.6.0-ci.1191` |
| `Il2CppInterop.HarmonySupport` | `1.5.3` | `1.6.0-ci.1191` |
| `Il2CppInterop.Runtime`        | `1.5.3` | `1.6.0-ci.1191` |

- `Il2CppInterop.ReferenceLibs` stays at `1.0.0`; `HarmonyX 2.10.2`, `Iced 1.21.0`, `MonoMod.RuntimeDetour 22.7.31.1`, etc. are unchanged.
- `Samboy063.Cpp2IL.Core` keeps its csproj version `2022.1.0-development.1452`; before compiling, the NuGet cache is overwritten with the Cpp2IL nightly 22 DLLs.
- Reason: the Cpp2IL `2022.1.0-development.1452` paired with `1.5.3` only supports IL2CPP metadata `23-106`;
  when it sees 108 it reports `Unsupported metadata version found! We support 23-106, got 108` on startup;
  the Cpp2IL 22 paired with 1.6.0-ci.1191 supports up to 108.

### 2. Source adaptation (Il2CppInterop 1.6.0 API change)

File: `src/BepInEx-master/Runtimes/Unity/BepInEx.Unity.IL2CPP/Il2CppInteropManager.cs` (inside `Initialize()`, line 246)

```diff
-                                UnityVersion = new Version(unityVersion.Major, unityVersion.Minor, unityVersion.Build),
+                                UnityVersion = unityVersion,
```

- In 1.6.0 the type of `RuntimeConfiguration.UnityVersion` is `AssetRipper.Primitives.UnityVersion`
  (`System.Version` no longer has an implicit conversion; the old form fails to compile with `CS0029`).
- `UnityInfo.Version` is already an `AssetRipper.Primitives.UnityVersion`, so it can be assigned directly.

### 3. Compile-time binary dependency replacement

| File                  | Original version            | Replaced with             | Source                                                                  |
| --------------------- | --------------------------- | ------------------------- | ----------------------------------------------------------------------- |
| `Cpp2IL.Core.dll`     | `2022.1.0-development.1452` | `2022.1.0-pre-release.22` | Cpp2IL nightly run 46156842681 (`Cpp2IL-Netframework472-Windows.zip`)   |
| `LibCpp2IL.dll`       | `2022.1.0-development.1452` | `2022.1.0-pre-release.22` | Same as above                                                           |
| `AssetRipper.CIL.dll` | `1.2.2.0`                   | `1.3.2.0`                 | Same as above (referenced by the new `Cpp2IL.Core`)                     |

### 4. Differences of the release package vs official `6.0.0-be.793`

- `BepInEx/core/`: replaced with this build's `BepInEx.Unity.IL2CPP.dll`, `Il2CppInterop.* 1.6.0-ci.1191`,
  `Cpp2IL.Core.dll` / `LibCpp2IL.dll` (pre-release.22), `AssetRipper.CIL.dll` (1.3.2.0);
  - added `TerraFX.Interop.Windows.dll` (`Il2CppInterop.Runtime 1.6.0` references it)
- also includes `BepInEx/unity-libs/6000.6.12.zip` (the first interop generation needs no network download of the Unity base libraries)
- `dotnet/`, `winhttp.dll`, `doorstop_config.ini`, `.doorstop_version`, `changelog.txt` are taken as-is from the official bleeding edge be.793 package

## Source tree

`src/BepInEx-master/` = the upstream `master` @ `dbc82f0` source plus the changes above.

## Build

Requires .NET SDK (`dotnet` 8.0.x)

1. **Download Cpp2IL nightly 22**:

   ```
   https://nightly.link/SamboyCoding/Cpp2IL/actions/runs/46156842681/Cpp2IL-Netframework472-Windows.zip
   ```

   After extracting you get `Cpp2IL.Core.dll`, `LibCpp2IL.dll`, `AssetRipper.CIL.dll`, etc.

2. **Put the new Cpp2IL into the NuGet cache** (`%USERPROFILE%/.nuget/packages/`):

   - `samboy063.cpp2il.core/2022.1.0-development.1452/lib/net6.0/Cpp2IL.Core.dll`
     ← `Cpp2IL.Core.dll` from the nightly package
   - `samboy063.libcpp2il/2022.1.0-development.1452/lib/net6.0/LibCpp2IL.dll`
     ← `LibCpp2IL.dll` from the nightly package

   This keeps `Samboy063.Cpp2IL.Core Version="2022.1.0-development.1452"` in the `csproj`
   unchanged (NuGet only has 1452) and only replaces the two assemblies that actually take part in compilation.

3. **Compile** (under `src/BepInEx-master/`; `dotnet` pulls `Il2CppInterop 1.6.0-ci.1191` etc. from NuGet):

   ```
   dotnet run --project build/Build.csproj -- --target Compile --build-type BleedingEdge --build-id 999
   ```

   Output: `bin/Unity.IL2CPP/` (`BepInEx.Unity.IL2CPP.dll`, `Il2CppInterop.*.dll`, `Cpp2IL.Core.dll`, `LibCpp2IL.dll`, etc.).
   In this source tree `build/Program.cs` also runs `DownloadDependencies`/`MakeDist` after `Compile`,
   but `DownloadDependencies` downloads Doorstop etc. from `github.com` and may abort due to network failure; just use `bin/Unity.IL2CPP/` directly.

4. **Replace `AssetRipper.CIL.dll`**: the build output has 1.2.2.0 by default (the original BepInEx dependency); copy
   `AssetRipper.CIL.dll` (1.3.2.0) from the nightly package to `bin/Unity.IL2CPP/AssetRipper.CIL.dll` (and the final `BepInEx/core/`) to overwrite it.

5. **Assemble the package**: base it on the official bleeding edge `6.0.0-be.793` package (`il2cpp_win_x64_be793.zip`) layout
   (`dotnet/`, `winhttp.dll`, `doorstop_config.ini`, `.doorstop_version`, `changelog.txt`),
   put the previous step's output in `BepInEx/core/`, keep `dobby.dll` (bundled with official be.793);
   also add:
   - `BepInEx/unity-libs/6000.6.12.zip` (copied from the game directory / Unity base libs)
   - empty `BepInEx/plugins/`, `BepInEx/patchers/`

   Note: `Il2CppInterop.Runtime 1.6.0` references `TerraFX.Interop.Windows.dll`; it **must** also be put in `BepInEx/core/`.

## Release package

`BepInEx-6.0.0-be.999-v108-win-x64.zip`

Extract to the game root directory (same level as `infalsus.exe`) and overwrite:

- close the game first;
- the first launch takes about 30 seconds to generate interop (log: `Using actual IL2CPP Metadata version 108`);
- `BepInEx/plugins` and `BepInEx/patchers` are empty, put your plugins in yourself;
- includes `unity-libs/6000.6.12.zip`, so the first generation needs no network.

## Third-party components and licenses

See `NOTICE.md`. Main ones:

- BepInEx: LGPL-2.1 (upstream `github.com/BepInEx/BepInEx`)
- Cpp2IL / LibCpp2IL / TerraFX.Interop.Windows: MIT
- Il2CppInterop.*: LGPL-3.0-only (upstream `nuget.bepinex.dev`)
- `dotnet/` runtime, Unity base libs, `winhttp.dll`: from the official BepInEx bleeding edge package / official Unity libraries

`src/BepInEx-master/` keeps the upstream `LICENSE` text and all copyright notices.
