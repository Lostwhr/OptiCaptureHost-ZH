OptiCaptureHost - ReShade 深度（可选、实验性）              作者 MK-JH  https://t.me/MKJH_APPS

这是什么
  OptiCaptureHost 自带的输出缩放（FSR 3 / FSR 4 / DLSS）默认使用平面深度，因为捕获到的画面没有深度信息。
  借助这个辅助工具，由 ReShade 找到的游戏真实深度缓冲会共享给宿主。它只用于宿主自身的
  输出缩放模式。在启动器顶部选择“深度”：选“ReShade”会把输出缩放切换为 DLSS · 质量，
  选“平面”则是普通模式，并把输出缩放设为“关闭”。

需要什么
  * 64 位游戏，使用 Direct3D 11 / Direct3D 12（GPU 共享纹理），或 Direct3D 9 / Direct3D 10 / OpenGL / Vulkan（CPU 共享缓冲）。
  * 该游戏中已安装 ReShade（从 reshade.me 下载的 6+ “带附加组件支持”版本）。
  * 不要用于带反作弊的在线游戏：注入 ReShade 可能导致封号。仅限单机游戏。

操作步骤
  1. 先为游戏安装 ReShade（“带附加组件支持”版本）。
  2. 把所需文件（例如 OptiCaptureDepth.addon64 和 reshade-shaders\Shaders\OptiCaptureDepth.fx）放到启动器
     旁边的“ReShade depth”文件夹中。
  3. 在启动器中选中你的游戏，打开“深度”，点击“安装 ReShade 文件”。启动器会完全关闭游戏，
     把所需文件复制到游戏 exe 旁边，然后重新启动游戏（启动器保持打开）。
     （也可以手动把 OptiCaptureDepth.addon64 复制到游戏 exe 旁，把 OptiCaptureDepth.fx 复制到 reshade-shaders\Shaders。）
  4. 在游戏中打开 ReShade 菜单（Home 键），勾选“OptiCaptureDepth”。用 ReShade 自带的
     “DisplayDepth”效果确认深度已被找到（reversed / 上下颠倒 / logarithmic 设置同样适用）。
  5. 在启动器中选择 深度 -> ReShade，确认输出缩放已设置（FSR3/4 或 DLSS），然后点击“开始”。
  启动器的“深度”窗口会显示宿主看到的状态：等待中 / 正在接收 / 尺寸不一致 / 无法打开 / 没有新画面。

需要了解
  * 只有当深度与捕获画面尺寸相同时，宿主才会复制深度（即窗口尺寸与画面尺寸一致）。
  * 在 Direct3D 11 和 12 上深度通过 GPU 共享；在 Direct3D 9、Direct3D 10、OpenGL 和 Vulkan 上会回退到 CPU
    共享内存缓冲，高分辨率下可能增加额外的 CPU / 内存开销。
  * 深度与捕获画面并非逐帧严格对齐（捕获会晚 1-2 帧），因此可能略微超前。
  * 这里的一切都不会改变 OptiScaler 的帧生成；它只向宿主自身的 FSR 3/4 / DLSS 输出缩放提供深度。
  * 如果出现问题，请发送 OptiCaptureHost.log 和 ReShade.log。

许可证：该附加组件属于 OptiCaptureHost（GPL-3.0，© MK-JH）。它使用 ReShade 的公开头文件编译
（BSD-3-Clause，© Patrick Mours）：详见 ReShade-LICENSE.txt。
