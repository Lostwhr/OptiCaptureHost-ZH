<div align="center">

# OptiCaptureHost 中文版

### 让**任意**游戏窗口都能用上帧生成和现代超分 —— 现已开源。
**FSR 4 · XeSS · 多帧生成最高 6x · DLSS / FSR 3-4 输出缩放** —— 无需改动游戏本体。

[![最新版本](https://img.shields.io/github/v/release/tegraultra/OptiCaptureHost?style=for-the-badge&label=download)](../../releases/latest)
[![构建状态](https://img.shields.io/github/actions/workflow/status/tegraultra/OptiCaptureHost/build.yml?style=for-the-badge&label=build)](../../actions)
[![平台](https://img.shields.io/badge/Windows-10%20%2F%2011%20x64-0078d4?style=for-the-badge)](#运行要求)
[![许可证](https://img.shields.io/badge/license-GPL--3.0-blue?style=for-the-badge)](LICENSE)
[![Telegram](https://img.shields.io/badge/Telegram-MKJH__APPS-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/MKJH_APPS)

**原作者：MK-JH ｜ 中文版：界面、提示、日志说明与文档已汉化，功能与上游一致**

</div>

---

> **关于本中文版**
> - 发布位置：本人在 Fork 上的 `localization/zh-CN-ZH` 分支，[Release 下载](https://github.com/Lostwhr/OptiCaptureHost/releases/latest)。未修改上游仓库、未创建 Pull Request。
> - 启动器界面、状态提示、弹窗、右键菜单、快捷键说明、ReShade/DLSS 5 面板全部已汉化。
> - 界面字体已改为 **Microsoft YaHei（微软雅黑）**，确保中文正常显示。
> - 配置文件名、INI 键名、命令行参数、注册表路径、DLL 文件名保持原样，保证与 OptiScaler / RTSS / ReShade 的兼容性。
> - 源代码为 UTF-8 编码，CMake 已启用 `/utf-8`，可直接用 Visual Studio 2022 编译。
> - 首次编译后如界面仍显示英文，请确认使用的是本目录下的源码，而非上游原版。

## 这是什么？

**在任意游戏、应用或窗口中运行 OptiScaler。** OptiCaptureHost 是一个「窗口捕获 + Direct3D 12 浮层」工具，能让 DLSS 5、DLSS、FSR 3/4 和 XeSS 超分、全部帧生成与多帧生成（最高 6x），以及 OptiScaler 的其他功能发挥作用，且完全不碰游戏本体。

[OptiScaler](https://github.com/janblade/OptiScaler-F5-DLSSNR-Multipass) 可以给游戏加入帧生成和更好的超分，但前提是它能 hook 到那个游戏。很多游戏无法被 hook：老引擎、仅支持 DX11 的游戏、带防篡改的启动器、模拟器、视频播放器等。

**OptiCaptureHost 走了另一条路。** 它用 Windows Graphics Capture 捕获游戏窗口，并在自己的 Direct3D 12 flip-model 浮层中显示。对 OptiScaler 来说，这个浮层就像一个普通的现代游戏，于是它可以正常处理画面。游戏本身**从未被注入、打补丁或修改**。

```
 你的游戏  ──(窗口捕获)──▶  OptiCaptureHost  ──▶  D3D12 浮层  ──▶  OptiScaler  ──▶  你的显示器
  (原封不动)                  运动估计 + 缩放        (flip model)      FG / FSR 4 / XeSS
```

项目包含两个程序：

| 程序 | 作用 |
|---|---|
| `OptiCaptureLauncher.exe` | 控制面板：选择游戏、配置档、帧生成、帧率限制、输出缩放，写入 `OptiScaler.ini`。 |
| `OptiCaptureHost.exe` | 启动器拉起的捕获 + 浮层 + 超分工作进程。 |

<div align="center">

![OptiCaptureHost 启动器](docs/launcher.png)

</div>

## 主要特性

- **几乎适用于任何窗口程序** —— DX9、DX11、DX12、Vulkan、OpenGL、模拟器都行。
- **多帧生成 2x 到 6x** —— 支持 Intel XeFG 和基于 DLSSG 的模式。
- **一键配置档** —— *无帧生成*、*x2 / x3 / x4（新显卡）*、*x2 / x3 / x4（旧显卡）*：帧生成、帧率限制和呈现模式一起设置。
- **输出缩放** —— 让游戏以较低分辨率运行，由宿主放大到你的显示器：

  | 方式 | 说明 |
  |---|---|
  | **DLSS** | NVIDIA DLSS 超分（RTX 显卡，需要 `nvngx_dlss.dll`） |
  | **FSR 3 / 4** | AMD FidelityFX 超分（任意显卡，需要 `amd_fidelityfx_dx12.dll`，即 AMD 的 `amd_fidelityfx_upscaler_dx12.dll` 改名而来） |
  | FSR 1 | EASU + RCAS，无需额外文件 |
  | NIS | NVIDIA Image Scaling，无需额外文件 |
  | 双线性 | 普通缩放 |

  档位：**原生（1x）**、**质量（1.5x）**、**均衡（1.7x）**、**性能（2x）**。
- **宿主自行估计运动** —— 窗口捕获没有运动矢量，宿主会在 GPU 上从连续帧中估计（块匹配、亚像素细化、时域稳定、响应遮罩）。
- **深度来源（可选、实验性）** —— 默认宿主自带的 FSR 3 / 4 和 DLSS 使用平面深度，不向游戏注入任何内容。启动器中的 **深度** 面板可切换到 **ReShade**：一个小型 ReShade 附加组件（完整包中的 `ReShade depth` 文件夹）把游戏的真实深度缓冲共享给宿主。仅支持 Direct3D 11 / 12 和单机游戏。详见 `ReShade depth/README.txt`。
- **Opti 超分器选择** —— FSR 3.1.6、FSR 4.1.2、DLSS 3.7、DittoSR、XeSS、DLSS；选择后会写入 `OptiScaler.ini` 并把对应超分器的文件夹复制到 exe 旁边。
- 内置帧率限制器、低延迟呈现模式、垂直同步开/关/自动、可配置快捷键、实时状态面板。

## 运行要求

- Windows 10（2004 或更高版本）或 Windows 11，64 位
- 支持 DirectX 12 的显卡（Intel Arc、NVIDIA、AMD）
- 游戏必须是 **无边框全屏或窗口模式**（不支持独占全屏）
- OptiScaler 文件（不包含，见下文）
- 可选：RivaTuner Statistics Server（帧率限制）、NVIDIA RTX 显卡（DLSS）

## 快速开始（普通用户）

1. 从[最新版本](../../releases/latest)下载 `OptiCaptureHost-<版本>-win64.zip`，解压到单独文件夹。
2. **获取 OptiScaler。** 从 [OptiScaler-F5-DLSSNR-Multipass](https://github.com/janblade/OptiScaler-F5-DLSSNR-Multipass) 仓库（janblade 的 OptiScaler 分支）下载 OptiScaler 构建，**重命名为 `dxgi.dll`**，连同它的 `OptiScaler.ini` 一起放到程序安装目录。
   **更新 OptiScaler** 时，从同一仓库下载新版本，再次重命名为 `dxgi.dll` 并替换安装目录中的旧文件。
3. 添加你的帧生成 / 超分器文件（见下文）。可选：把 `amd_fidelityfx_dx12.dll`（FSR 3/4）和 `nvngx_dlss.dll`（DLSS）放在 exe 旁边。`amd_fidelityfx_dx12.dll` 是 AMD 官方的 `amd_fidelityfx_upscaler_dx12.dll`（FidelityFX SDK，[下载](https://gpuopen.com/download-fsr-sdk/)）**改名**而来，文件内容未做任何修改。
4. 以无边框 / 窗口模式启动游戏，运行 `OptiCaptureLauncher.exe`，点选游戏，选择配置档，点击 **开始**。
5. **让 OptiScaler 连接到宿主。** 有两种方式，任选其一：
   - **通过 OptiScaler 自身（点击“开始”之后）：** 先点 **开始**，然后打开 OptiScaler 菜单（按键显示在启动器状态栏），在 **Optical F5Low** 区域启用 **NR + Frame Generation**。
   - **通过启动器的输出缩放（点击“开始”之前）：** 先在 **输出缩放** 中选择 **FSR3/4** 或 **DLSS**，然后再点 **开始**。
     这种方式需要 DLSS / FSR 文件（`nvngx_dlss.dll`、`amd_fidelityfx_dx12.dll`）**位于程序目录中**。

   无论哪种方式，OptiScaler 都会挂到宿主上，其超分和帧生成即可开始工作。

   **OptiScaler 菜单按键：** 通常是 **Insert**。如果 **Insert** 在游戏中打不开菜单，请按 **Ctrl + Shift + F10**。
   关闭 OptiScaler 菜单后，请按 **Ctrl + Shift + F11** 把焦点还给游戏。**不按的话，手柄、鼠标和键盘在游戏中都无法使用。**

> **完整包：** 上述所有文件都已准备好，开箱即用。

> 源码仓库和体积较小的 `OptiCaptureHost-<版本>-win64.zip` **不含**任何第三方运行库。这些文件归各自作者所有，请从官方渠道获取。

### 完整包

每个版本旁边还可能提供 **完整包**，其中已包含第三方文件（OptiScaler、FSR 3/4、DLSS、Intel XeSS、DLSS Enabler），均未做修改，许可证文本位于 `licenses` 文件夹。各组件保留各自的许可证，详见 [NOTICE.md](NOTICE.md)。

**需要单独下载**并放到程序目录中（因许可原因未包含）：

- **DittoSR**：[github.com/Vancete/DittoSR/releases](https://github.com/Vancete/DittoSR/releases)，把它的文件复制到 `DittoSR` 文件夹。
- **`nvngx_dlssnr.dll`**（DLSS 5 运行库，**可选**）：仅 DLSS 5 需要，其他功能不依赖它。DLSS 5 需要该文件的 **310.9.16 版本**。本项目不分发此文件，请自行从可信来源获取并确认你有权使用。

## ReShade 深度（GPU 与 CPU 共享内存）

默认情况下，宿主自带的时域超分（**FSR 3/4** 或 **DLSS**）对捕获窗口使用平面深度缓冲，因此游戏本身不需要任何额外文件或插件。当你在 **深度** 面板启用 **ReShade** 时，`OptiCaptureDepth` 会读取游戏的线性化深度（`OptiCaptureDepth.fx` 中的 `OC_LinearDepth`）并共享给 `OptiCaptureHost.exe`：

- **Direct3D 11 和 Direct3D 12（GPU 路径）：** 创建一个带 NT 句柄的共享 `R32_FLOAT` 纹理（`Local\OptiCaptureDepth_<PID>`），通过 `OpenSharedHandle` 和 `CopyResource` 在 GPU 上直接复制到 `fsrDepth_`。
- **Direct3D 9、Direct3D 10、OpenGL 和 Vulkan（CPU 路径）：** 由于这些 API 的 NT 共享 GPU 纹理句柄无法跨到 D3D12，附加组件会把深度纹理复制到暂存缓冲（`memory_heap::gpu_to_cpu`），在 CPU 上映射，再把浮点深度行写入共享内存缓冲（`Local\OptiCaptureDepthCpu_<PID>`）。`OptiCaptureHost.exe` 读取该缓冲到 D3D12 上传缓冲，再通过 `CopyTextureRegion` 上传到 `fsrDepth_`。

### 如何安装和使用 ReShade 深度

1. **先安装带附加组件支持的 ReShade：** 从 [reshade.me](https://reshade.me) 下载 ReShade 6+（**带附加组件支持**）并安装到你的游戏。启动器的安装按钮只复制所需的辅助文件 —— 它不会安装 ReShade 本身。
2. **准备 `ReShade depth` 文件夹：** 把所需文件放到 `OptiCaptureLauncher.exe` 旁边的 `ReShade depth` 文件夹中（可以在 **深度** 面板点击 **打开“ReShade depth”文件夹** 来创建/打开）。通常包含 `OptiCaptureDepth.addon64`、`OptiCaptureDepth.fx`（位于 `reshade-shaders\Shaders\`）以及所需的 `.ini` 文件。
3. **安装到选中的游戏：** 在启动器中选中正在运行的游戏，打开 **深度** 面板，点击 **安装 ReShade 文件**。
   - 启动器会先**完全关闭选中的游戏**，以免文件被占用。
   - 从游戏 exe 旁边的 `ReShade depth` 文件夹**只复制所需文件**。
   - 从游戏可执行文件**重新启动游戏**，同时**保持启动器窗口打开**。
   - 当游戏目录中出现 `OptiCapture.ini`、`OptiCaptureDepth.addon64` 和 `reshade-shaders\Shaders\OptiCaptureDepth.fx` 后，安装按钮会变成**绿色**并显示 **已安装**。
4. **在 ReShade 中启用并开始捕获：**
   - 在游戏中打开 ReShade 浮层（`Home` 键），勾选 **OptiCaptureDepth**，并用 ReShade 的 **DisplayDepth** 效果验证深度检测（必要时调整 reversed / logarithmic / flip depth 设置）。
   - 在启动器的 **深度** 面板选择 **ReShade**（会自动把输出缩放设为 **DLSS · 质量**；选择 **平面** 则把输出缩放设为**关闭**），确认输出缩放为 **FSR3/4** 或 **DLSS**，然后点 **开始**。
   - 观察 **深度** 面板中的实时状态框（**正在接收 W×H**、**尺寸不一致**、**无法打开**、**没有新画面**、**等待附加组件**）。

> **重要提示：** ReShade **仅用于单机游戏**（在线游戏的反作弊系统可能把 ReShade / 附加组件判定为作弊并封号）。D3D9/D3D10/OpenGL/Vulkan 上的 CPU 深度传输每帧都通过系统内存复制深度数据，在高分辨率下可能增加 CPU / 内存开销。只有当深度尺寸与捕获画面尺寸（`width_ × height_` 一致）时才算匹配成功。

## 管理员权限与 RTSS

启动器本身以**普通程序**运行（非管理员），这样它启动的游戏快捷键才能正常工作。

帧率限制器和屏幕显示是通过写入 RivaTuner Statistics Server（RTSS）的配置文件来设置的。RTSS 通常安装在 `Program Files` 中，Windows 只允许管理员写入该目录。因此：

- 当你点击 **应用**（或开始）而 RTSS 未接受更改时，启动器会仅为该步骤以**管理员身份**启动自己的第二个副本，Windows 会弹出 **UAC 提示**。点击 **是**。如果点击 **否**，限制不会被写入，启动器会提示；再次点击“应用”并允许即可。
- 如果**游戏以管理员身份运行**而启动器不是，启动器也会请求权限来更改游戏窗口。
- 除非你选择宿主作为限制目标，否则 `OptiCaptureHost.exe` 始终拥有自己的 RTSS 配置档，限制值固定为 **0**（不限制）。
- 应用设置时请保持 **RTSS 运行**。如果未安装 RTSS，启动器会提示你，其余功能仍可正常使用。
- 你的 RTSS **全局（Global）** 配置档永远不会被修改；启动器只编辑游戏（或宿主）的配置档，并在关闭限制器时还原。
- 想避免每次弹窗，可以自己以管理员身份运行启动器（右键 → 以管理员身份运行），但这样从它启动的游戏也会以管理员身份运行。

## 从源码编译

需要 **Windows**、**Visual Studio 2022**（Desktop development with C++）和 **CMake 3.20+**。

```powershell
git clone https://github.com/tegraultra/OptiCaptureHost.git
cd OptiCaptureHost
cmake -S . -B build -A x64
cmake --build build --config Release
# build\Release\OptiCaptureHost.exe、build\Release\OptiCaptureLauncher.exe
```

**DLSS 支持在编译阶段是可选的。** NVIDIA 的 NGX SDK 不存储在本仓库中（它有独立许可证）。GitHub Actions 工作流会在编译前从 NVIDIA 公共仓库下载到 `third_party/ngx`。如果你在本地编译，请把 NVIDIA 的头文件复制到 `third_party/ngx/include`，把 `nvsdk_ngx_s.lib` 复制到 `third_party/ngx/lib`；没有这些文件时，CMake 会编译出**不含 DLSS** 的宿主，日志中也会说明。

> 本中文版源码已启用 `/utf-8`（见 `CMakeLists.txt`），直接用上述命令编译即可得到中文界面。

**持续构建：** 每次推送都会运行 [`build.yml`](.github/workflows/build.yml)。在 `main` 分支上会发布以 `src/version.h` 命名的版本（标签 `vX.Y.Z`），旧版本会保留。

## 项目结构

```
src/
  main.cpp               宿主：捕获、D3D12 浮层、超分通道、FSR/DLSS 集成
  launcher.cpp           启动器界面（GDI+）、配置档、OptiScaler.ini 写入
  settings.h             所有设置项、OptiCaptureHost.ini 读写
  version.h              版本号唯一定义处
  upscale_shader.h       FSR 1（EASU/RCAS）着色器        （AMD，MIT）
  nis_shader.h/_config.h NVIDIA Image Scaling            （NVIDIA，MIT）
  fsr_flow_shader.h      运动矢量（块搜索 + 逐像素通道）
  depth_share.h          ReShade 深度附加组件与宿主之间的数据交换
  reshade_addon/         可选 ReShade 附加组件（OptiCaptureDepth.addon64），单独编译
reshade/                 OptiCaptureDepth.fx（ReShade 效果）与附加组件 README
third_party/ffx/         AMD FidelityFX API 头文件       （MIT）
```

### 改哪里

- **运动估计**（对 DLSS / FSR 3 画质影响最大）：`fsr_flow_shader.h`。新思路应放在**新的、可切换的模块**中，并保留现有模块。
- **启动器选项：** 在 `launcher.cpp` 中添加 id，在 `Paint` 中绘制，在 `OnClick` 中处理，在 `settings.h` 中存储。
- `motionVectorScale` 请保持 `{1, -1}`；矢量方向是从当前像素指向它在上一帧的位置。

### 参与贡献

欢迎 Pull Request 和 issue。请：

1. 保持改动聚焦；每个 PR 只做一项功能或修复。
2. 说明测试环境（显卡、游戏、超分器）。CI 只检查能否编译。
3. 画质相关改动请附上简短的前后对比片段和 `OptiCaptureHost.log`。
4. 不要向仓库添加第三方二进制文件（AMD、NVIDIA、Intel、OptiScaler 的 DLL）。

## 需要了解

- **延迟：** 捕获会多一跳；在点击“开始”时关闭 VSync 可获得最低延迟。
- **鼠标：** 开启输出缩放时，指针不会重新映射。
- **对捕获画面使用时域超分：** 没有游戏自身的抖动，默认也没有真实深度（下面的可选 ReShade 深度源会改变这一点），所以 DLSS / FSR 3 只能基于测得的运动工作，画面比游戏内原生集成稍软。FSR 4 表现最好。这部分属于实验性功能。
- **在线游戏：** 捕获并调整窗口大小仍可能触发某些反作弊系统。请自行权衡。

## 故障排查

| 问题 | 尝试 |
|---|---|
| 启动器提示宿主已停止 | 打开 exe 旁边的 `OptiCaptureHost.log`，最后几行会说明原因。 |
| 输出缩放回退到 FSR 1 | 日志中会指出缺失的文件（`nvngx_dlss.dll` / `amd_fidelityfx_dx12.dll`）。 |
| 画面黑屏或卡住 | 游戏必须是无边框 / 窗口模式。 |
| 没有帧率限制器 | 安装 RivaTuner Statistics Server（RTSS）并保持运行，然后阅读上文“管理员权限与 RTSS”。 |

## 第三方组件

| 组件 | 许可证 |
|---|---|
| FSR 1 EASU/RCAS 着色器代码、FidelityFX API 头文件（AMD） | MIT |
| NVIDIA Image Scaling（NIS）着色器代码 | MIT |
| NVIDIA NGX / DLSS SDK 头文件 | NVIDIA 许可证；**在编译时下载，不在本仓库中** |
| OptiScaler、AMD / NVIDIA / Intel 运行库 | 各自许可证；未包含 |

**本产品使用 NVIDIA DLSS。** NVIDIA、NVIDIA RTX、DLSS 和 GeForce 是 NVIDIA Corporation 的商标。完整包中的 DLSS 文件归 NVIDIA 所有，与本应用一起未经修改地分发（绝不作为独立产品分发），并受 NVIDIA RTX SDK 许可证约束（`licenses/NVIDIA-RTX-SDK-LICENSE_DLSS.txt`）。NVIDIA Streamline 文件采用 MIT 许可证（`licenses/NVIDIA-Streamline-LICENSE_MIT.txt`）。任何再分发者都必须保留这些许可条款。

所有商标归各自所有者所有。本项目与包括 NVIDIA 在内的任何一方均无关联，也未获得其背书。

## 支持

Telegram **[@MKJH_APPS](https://t.me/MKJH_APPS)** · 错误与建议：[issues](../../issues)（请附上 `OptiCaptureHost.log`）。

## 许可证

OptiCaptureHost 是基于 **GNU General Public License v3.0** 发布的自由软件（[LICENSE](LICENSE)），© MK-JH：
你可以使用、研究、修改和分享它，任何基于它分发的作品都必须保持 GPL-3.0 并公开源码。
第三方组件保留各自的许可证（见上表）。

---

<div align="center">原作者 <b>MK-JH</b> · <a href="https://t.me/MKJH_APPS">t.me/MKJH_APPS</a> ｜ 中文界面与文档汉化</div>
