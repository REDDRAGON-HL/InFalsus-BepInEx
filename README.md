# In Falsus BepInEx 6.0.0-be.999 (IL2CPP metadata 108)

**非官方构建**：基于 BepInEx 官方源码重新编译，用来让 BepInEx 支持 In Falsus 1.0.8 使用的
IL2CPP metadata v108。不是 BepInEx 官方发布。

- 上游仓库：<https://github.com/BepInEx/BepInEx>
- 上游分支 / 提交：`master` @ `dbc82f05b8ea34833de5b6a723eb60dd8398e0b1`（对应官方 bleeding edge `6.0.0-be.793`）
- 构建号：`6.0.0-be.999`
- 许可：LGPL-2.1（见 `LICENSE`；上游版权归 BepInEx Team 等原作者）
- 改动补丁：`108-changes.diff`

## 改了什么

游戏 1.5.0 把 `global-metadata.dat` 的 IL2CPP 版本升到了 **108**。官方 BepInEx 6.0.0-be.788/793
内置的 Cpp2IL 只支持到 `23-106`，启动会报：

```
Unsupported metadata version found! We support 23-106, got 108
```

本构建把相关依赖升级到了支持 v108 的版本：

| 依赖                                                     | 原版本                    | 本构建                                                               |
| -------------------------------------------------------- | ------------------------- | -------------------------------------------------------------------- |
| `Il2CppInterop.Generator` / `HarmonySupport` / `Runtime` | 1.5.3                     | **1.6.0-ci.1191**                                                    |
| `Cpp2IL.Core` / `LibCpp2IL`                              | 2022.1.0-development.1452 | **2022.1.0-pre-release.22**（Cpp2IL nightly run 46156842681）        |
| `AssetRipper.CIL`                                        | 1.2.2.0                   | **1.3.2.0**（来自同一 nightly Cpp2IL 包；新 Cpp2IL.Core 的引用要求） |

## 详细改动

相对上游 `master` @ `dbc82f0`，共改动 3 个文件（见 `108-changes.diff`），其余是构建依赖替换。
`Directory.Build.props` 在 Release 构建中将源码根目录映射为 `/_/` 并关闭 Source Link，保留异常堆栈中的文件名和行号，不写入构建机的本地路径。

### 1. 依赖版本升级

文件：`src/BepInEx-master/Runtimes/Unity/BepInEx.Unity.IL2CPP/BepInEx.Unity.IL2CPP.csproj`

| 包                             | 改前    | 改后            |
| ------------------------------ | ------- | --------------- |
| `Il2CppInterop.Generator`      | `1.5.3` | `1.6.0-ci.1191` |
| `Il2CppInterop.HarmonySupport` | `1.5.3` | `1.6.0-ci.1191` |
| `Il2CppInterop.Runtime`        | `1.5.3` | `1.6.0-ci.1191` |

- `Il2CppInterop.ReferenceLibs` 保持 `1.0.0`；`HarmonyX 2.10.2`、`Iced 1.21.0`、`MonoMod.RuntimeDetour 22.7.31.1` 等未变。
- `Samboy063.Cpp2IL.Core` 的 csproj 版本号保持 `2022.1.0-development.1452`；实际编译前用 Cpp2IL nightly 22 的 DLL 覆盖 NuGet 缓存。
- 原因：`1.5.3` 配套的 Cpp2IL `2022.1.0-development.1452` 只支持 IL2CPP metadata `23-106`，
  遇到 108 会在启动时直接报 `Unsupported metadata version found! We support 23-106, got 108`；
  1.6.0-ci.1191 配套的 Cpp2IL 22 支持到 108。

### 2. 源码适配（Il2CppInterop 1.6.0 API 变化）

文件：`src/BepInEx-master/Runtimes/Unity/BepInEx.Unity.IL2CPP/Il2CppInteropManager.cs`（`Initialize()` 内，第 246 行）

```diff
-                                UnityVersion = new Version(unityVersion.Major, unityVersion.Minor, unityVersion.Build),
+                                UnityVersion = unityVersion,
```

- 1.6.0 的 `RuntimeConfiguration.UnityVersion` 类型是 `AssetRipper.Primitives.UnityVersion`
  （`System.Version` 不再有隐式转换，原写法编译报 `CS0029`）。
- `UnityInfo.Version` 本身就是 `AssetRipper.Primitives.UnityVersion`，直接赋值即可。

### 3. 编译期二进制依赖替换

| 文件                  | 原版本                      | 替换为                    | 来源                                                                   |
| --------------------- | --------------------------- | ------------------------- | ---------------------------------------------------------------------- |
| `Cpp2IL.Core.dll`     | `2022.1.0-development.1452` | `2022.1.0-pre-release.22` | Cpp2IL nightly run 46156842681（`Cpp2IL-Netframework472-Windows.zip`） |
| `LibCpp2IL.dll`       | `2022.1.0-development.1452` | `2022.1.0-pre-release.22` | 同上                                                                   |
| `AssetRipper.CIL.dll` | `1.2.2.0`                   | `1.3.2.0`                 | 同上（新 `Cpp2IL.Core` 的引用要求）                                    |

### 4. 发布包相对官方 `6.0.0-be.793` 的差异

- `BepInEx/core/`：换入本构建的 `BepInEx.Unity.IL2CPP.dll`、`Il2CppInterop.* 1.6.0-ci.1191`、
  `Cpp2IL.Core.dll` / `LibCpp2IL.dll`（pre-release.22）、`AssetRipper.CIL.dll`（1.3.2.0）；
  - 加入 `TerraFX.Interop.Windows.dll`（`Il2CppInterop.Runtime 1.6.0` 引用了它）
- 另带 `BepInEx/unity-libs/6000.6.12.zip`（首次生成 interop 不需要联网下载 Unity 基础库）
- `dotnet/`、`winhttp.dll`、`doorstop_config.ini`、`.doorstop_version`、`changelog.txt` 原样取自官方 bleeding edge be.793 包

## 源码树

`src/BepInEx-master/` = 上游 `master` @ `dbc82f0` 的源码，加上上面的改动。

## 构建

需要 .NET SDK（`dotnet` 8.0.x）

1. **下载 Cpp2IL nightly 22**：

   ```
   https://nightly.link/SamboyCoding/Cpp2IL/actions/runs/46156842681/Cpp2IL-Netframework472-Windows.zip
   ```

   解压后得到 `Cpp2IL.Core.dll`、`LibCpp2IL.dll`、`AssetRipper.CIL.dll` 等。

2. **把新版 Cpp2IL 放进 NuGet 缓存**（`%USERPROFILE%/.nuget/packages/`）：

   - `samboy063.cpp2il.core/2022.1.0-development.1452/lib/net6.0/Cpp2IL.Core.dll`
     ← nightly 包的 `Cpp2IL.Core.dll`
   - `samboy063.libcpp2il/2022.1.0-development.1452/lib/net6.0/LibCpp2IL.dll`
     ← nightly 包的 `LibCpp2IL.dll`

   这一步是为了保持 `csproj` 里 `Samboy063.Cpp2IL.Core Version="2022.1.0-development.1452"`
   不变（NuGet 上只有 1452），只换掉实际参与编译的两个程序集。

3. **编译**（`src/BepInEx-master/` 下；`dotnet` 会从 NuGet 拉 `Il2CppInterop 1.6.0-ci.1191` 等依赖）：

   ```
   dotnet run --project build/Build.csproj -- --target Compile --build-type BleedingEdge --build-id 999
   ```

   产物：`bin/Unity.IL2CPP/`（`BepInEx.Unity.IL2CPP.dll`、`Il2CppInterop.*.dll`、`Cpp2IL.Core.dll`、`LibCpp2IL.dll` 等）。
   本源码树的 `build/Program.cs` 在 `Compile` 之后还会跑 `DownloadDependencies`/`MakeDist`，
   但 `DownloadDependencies` 会去下 Doorstop 等到 `github.com`，可能因网络失败而中止；直接用 `bin/Unity.IL2CPP/` 即可。

4. **替换 `AssetRipper.CIL.dll`**：编译产物里默认是 1.2.2.0（BepInEx 原依赖），把 nightly 包里的
   `AssetRipper.CIL.dll`（1.3.2.0）复制到 `bin/Unity.IL2CPP/AssetRipper.CIL.dll`（和最终 `BepInEx/core/`）覆盖。

5. **组装包**：以官方 bleeding edge `6.0.0-be.793` 包（`il2cpp_win_x64_be793.zip`）的目录为基底
   （`dotnet/`、`winhttp.dll`、`doorstop_config.ini`、`.doorstop_version`、`changelog.txt`），
   `BepInEx/core/` 放入上一步的产物，保留 `dobby.dll`（官方 be.793 自带）；
   另加：
   - `BepInEx/unity-libs/6000.6.12.zip`（从游戏目录 / Unity base libs 复制）
   - 空的 `BepInEx/plugins/`、`BepInEx/patchers/`

   注意：`Il2CppInterop.Runtime 1.6.0` 引用 `TerraFX.Interop.Windows.dll`，**必须**一起放入 `BepInEx/core/`。

## 发布包

`BepInEx-6.0.0-be.999-v108-win-x64.zip`

解压到游戏根目录（与 `infalsus.exe` 同层）覆盖即可:

- 先关游戏；
- 首次启动会用约 30 秒生成 interop（日志：`Using actual IL2CPP Metadata version 108`）；
- `BepInEx/plugins` 和 `BepInEx/patchers` 为空，插件自行放入；
- 已带 `unity-libs/6000.6.12.zip`，首次生成无需联网。

## 第三方组件与许可

见 `NOTICE.md`。主要：

- BepInEx：LGPL-2.1（上游 `github.com/BepInEx/BepInEx`）
- Cpp2IL / LibCpp2IL / TerraFX.Interop.Windows：MIT
- Il2CppInterop.*：LGPL-3.0-only（上游 `nuget.bepinex.dev`）
- `dotnet/` 运行时、Unity base libs、`winhttp.dll`：来自 BepInEx 官方 bleeding edge 包 / Unity 官方库

`src/BepInEx-master/` 中保留了上游的 `LICENSE` 文本与全部版权声明。
