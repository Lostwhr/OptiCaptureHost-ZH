# 声明

OptiCaptureHost © MK-JH（许可证：[LICENSE](LICENSE)）。本仓库（OptiCaptureHost-ZH，简体中文汉化版）和 `OptiCaptureHost-ZH-<版本>-win64.zip` 只包含 OptiCaptureHost 自身的代码，以及下文“源码中包含”列出的组件。汉化仅涉及界面文案与界面适配，核心功能逻辑与上游一致。

## 源码中包含

- FSR 1 着色器代码与 FidelityFX API 头文件（`third_party/ffx`）：AMD，MIT。
- NVIDIA Image Scaling 着色器代码：NVIDIA，MIT。
- 启动器“源代码”按钮上的 GitHub 图标来自 GitHub 的 Octicons `mark-github` 图形（https://primer.style/foundations/icons，MIT）。GitHub 和 GitHub 徽标是 GitHub, Inc. 的商标；该按钮仅链接到本项目仓库。
- NVIDIA NGX / DLSS SDK 头文件：NVIDIA 许可证；在编译时下载，不属于本仓库。
- ReShade 附加组件头文件（https://github.com/crosire/reshade，BSD-3-Clause，Copyright (C) Patrick Mours）：在编译时下载，用于编译可选的 `OptiCaptureDepth.addon64`；许可证文本随附加组件一起提供（`ReShade depth/ReShade-LICENSE.txt`）。ReShade 本身不包含在内，由用户自行安装。ReShade 是独立项目，与本项目无关联。

## OptiScaler（小型 zip 中不包含）

OptiScaler 不属于本仓库。它作为 `dxgi.dll` 使用，需要用户自行从 [OptiScaler-F5-DLSSNR-Multipass](https://github.com/janblade/OptiScaler-F5-DLSSNR-Multipass) 仓库（janblade 的 OptiScaler 分支）下载，该仓库采用 **GNU General Public License v3.0** 许可证。OptiCaptureHost 未经修改地使用它；只是文件名改为 `dxgi.dll`。其许可证文本、版权声明和致谢位于那些仓库中（以及该分支的 `docs/CREDITS.md`），并适用于那些文件。

## 完整包（版本旁边的第三方文件）

可选的完整包**未经修改**地包含以下第三方文件，并附带其许可证文本（包中的 `licenses` 文件夹）。这些文件并非由 MK-JH 编写或授权；各自保留自己的许可证和版权，OptiCaptureHost 的许可证不适用于它们。如果你拥有其中某项文件的权利并希望移除或修改其声明，请提交 issue。

| 文件 | 是什么 | 许可证 / 来源 |
|---|---|---|
| `dxgi.dll`、`OptiScaler.ini` | OptiScaler（janblade 分支） | GPL-3.0，https://github.com/janblade/OptiScaler-F5-DLSSNR-Multipass |
| `amd_fidelityfx_dx12.dll`、FSR 4 文件 | AMD FidelityFX 超分（FSR 3 / FSR 4）。`amd_fidelityfx_dx12.dll` 只是 AMD 的 `amd_fidelityfx_upscaler_dx12.dll` 改名，内容未变 | AMD 许可证（在 FidelityFX SDK 包中），官方下载：https://gpuopen.com/download-fsr-sdk/ |
| `nvngx_dlss.dll` | NVIDIA DLSS 超分 | NVIDIA RTX SDK 许可证（`licenses/NVIDIA-RTX-SDK-LICENSE_DLSS.txt`，来自 https://github.com/NVIDIA/DLSS）：未经修改、仅随本应用一起分发、绝不单独分发；许可证必须随文件保留；不声称获得 NVIDIA 背书 |
| NVIDIA Streamline 文件 | NVIDIA Streamline | MIT（`licenses/NVIDIA-Streamline-LICENSE_MIT.txt`，来自 https://github.com/NVIDIAGameWorks/Streamline），请保留版权声明 |
| Intel XeSS 文件（超分与帧生成） | Intel XeSS | Intel Simplified Software License，二进制文件且未经修改，来自 Intel 官方 SDK |
| `dlss-enabler-headless.dll` | DLSS Enabler（headless），作者提供 | 授权页面：https://www.nexusmods.com/site/mods/757 （署名作者、不得修改、不得出售）；基于 dlssg-to-fsr3（Nukem9）、OptiScaler 等构建 |

### 未包含：请自行下载

以下文件**不在**包或仓库中。请从各自的来源下载并放到程序目录中：

| 文件 | 获取方式 |
|---|---|
| DittoSR（文件夹 `DittoSR`） | https://github.com/Vancete/DittoSR/releases （请查看那里的许可证） |
| `nvngx_dlssnr.dll`（DLSS 5 运行库），可选，版本 310.9.16，仅 DLSS 5 需要 | NVIDIA 没有公开下载地址；请自行从可信来源获取并确认你有权使用。本项目不分发。 |

本产品使用 NVIDIA DLSS。NVIDIA、NVIDIA RTX、DLSS 和 GeForce 是 NVIDIA Corporation 的商标。

所有商标归各自所有者所有。本项目与任何一方均无关联，也未获得其背书。
