# 第三方组件与许可说明

本仓库/dist 发布的是 In Falsus 的 BepInEx 6.0.0-be.999 非官方构建。上游 BepInEx 的软件与
许可证归其原作者所有；与本构建相关的第三方组件：

| 组件 | 来源 | 许可 |
| --- | --- | --- |
| BepInEx（核心、Preloader、IL2CPP runtime 等） | <https://github.com/BepInEx/BepInEx>，`master` @ `dbc82f05b8ea34833de5b6a723eb60dd8398e0b1` | LGPL-2.1（`LICENSE`） |
| Il2CppInterop.Common / Generator / HarmonySupport / Runtime | <https://nuget.bepinex.dev> 包 1.6.0-ci.1191 | LGPL-3.0-only |
| Cpp2IL / LibCpp2IL | <https://github.com/SamboyCoding/Cpp2IL>，nightly run 46156842681，包 2022.1.0-pre-release.22 | MIT |
| AssetRipper.CIL | 同上 Cpp2IL nightly 包，1.3.2.0 | 随 Cpp2IL 包（MIT） |
| TerraFX.Interop.Windows | NuGet 包 `terrafx.interop.windows` 10.0.22621.2 | MIT（<https://licenses.nuget.org/MIT>） |
| 其余 NuGet 依赖（HarmonyX、Iced、AsmResolver、MonoMod、Microsoft.Extensions.* 等） | `nuget.bepinex.dev` / `nuget.samboy.dev`（版本见 `src/BepInEx-master/**/*.csproj`） | 见各包 NuGet 元数据 |
| `dotnet/`（.NET 运行时） | BepInEx 官方 bleeding edge 包 `il2cpp_win_x64_be793.zip` | 见上游包内声明 |
| `winhttp.dll`、`doorstop_config.ini`、`.doorstop_version`、`changelog.txt` | 同上官方 bleeding edge 包 | 随 BepInEx |
| `BepInEx/unity-libs/6000.6.12.zip` | Unity 官方基础库（BepInEx 首次运行时自动下载的同一份） | Unity / 上游声明 |

本仓库不声称拥有上述上游组件；发布时请同时提供本仓库的 `src/` 源码与 `108-changes.diff`，
并保留上游 `LICENSE` 与所有版权声明。`BepInEx` 名称与原始发布均属上游作者。
