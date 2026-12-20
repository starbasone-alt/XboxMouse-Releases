# Xbox Mouse 更新日志 · Changelog

[下载最新正式版 / Latest release](https://github.com/starbasone-alt/XboxMouse-Releases/releases/latest)

## v2.4.1

[下载完整包 / Full package](https://github.com/starbasone-alt/XboxMouse-Releases/releases/download/v2.4.1/XboxMouse-2.4.1.zip)

- 新增 · 在控制中心直接开关智能切换、扳机震动和低电量提醒。
- 优化 · 多路并发下载，慢速分片自动切换线路并续传，重连时进度和速度显示更稳定。
- 优化 · 精简运行环境，主程序较 2.4.0 缩小约 61%。安装时自动检测并按需补齐运行库。
- 修复 · Beta 升级至同版或更高正式版时可直接点击「立即更新」。

已有环境可继续使用，无需卸载重装。首次安装时如缺少运行库，可能需要联网并确认 Windows 管理员授权。使用新版精简环境后，如需退回 2.4.0 或更早版本，请先用 2.4.1 卸载环境。

- New · Toggle smart switching, trigger vibration and low battery alerts in Control Center.
- Improved · Parallel downloads resume slow chunks on another route and show steadier progress and speed after reconnecting.
- Improved · The executable is about 61% smaller than in 2.4.0. Setup checks for and installs missing runtime libraries.
- Fixed · Beta users can select Update now for a matching or newer stable release.

Existing installations can stay in place. First-time setup may require internet access and Windows administrator approval. If you installed the new compact components, remove them from 2.4.1 before reverting to 2.4.0 or earlier.

[2.3.7 长期保留版 / 2.3.x archive](https://github.com/starbasone-alt/XboxMouse-Releases/releases/tag/v2.3.7)

## v2.4.0

[下载完整包 / Full package](https://github.com/starbasone-alt/XboxMouse-Releases/releases/download/v2.4.0/XboxMouse-2.4.0.zip)

- 新增 · 支持多手柄，主手柄可控制电脑，其他手柄可继续游戏。
- 新增 · 可为全部或指定游戏开启扳机震动增强。
- 优化 · 智能切换与扳机震动集中在游戏设置，模式切换使用双色悬浮提示。
- 优化 · 下载更新时可暂停、恢复或取消，自动重启会等待所有手柄空闲。

扳机增强默认关闭。请在启动游戏和 Steam 前开启。增强根据游戏的握把震动生成扳机效果，可能改变游戏原有的扳机反馈。

- New · Choose one controller for PC control while others keep playing.
- New · Enable trigger vibration for all or selected games.
- Improved · Manage switching and vibration in Game settings. Color-coded alerts show the active mode.
- Improved · Pause, resume or cancel downloads. Automatic restarts wait for all controllers to be idle.

Trigger enhancement is off by default. Enable it before starting Steam and your game. It uses grip rumble and may change native trigger feedback.

[2.3.7 长期保留版 / 2.3.x archive](https://github.com/starbasone-alt/XboxMouse-Releases/releases/tag/v2.3.7)

## v2.3.7

[2.3.x 最终版，长期保留 / Final 2.3.x release](https://github.com/starbasone-alt/XboxMouse-Releases/releases/tag/v2.3.7)

- 新增 · 支持多线程下载及实时速度显示，提升更新效率。
- 优化 · 加强配置文件安全保护及异常恢复能力。
- 优化 · 自动清理历史更新残留文件。
- New · Parallel update downloads with a live speed indicator.
- Improved · Settings integrity checks and automatic recovery.
- Improved · Automatic cleanup of leftover update files.

## v2.3.6

- 新增 · 可选择自动更新正式版，游戏中推迟重启。
- 新增 · 手动检查可试用 Beta 测试版，安装前提示风险。
- 新增 · 可从「关于与更新」前往 GitHub 反馈问题。
- New · Optional automatic stable updates defer restarts during gameplay.
- New · Check manually to try Beta releases after reviewing the risks.
- New · Open GitHub feedback from About & updates.

## v2.3.4

- 新增 · 在线更新显示下载进度和校验状态，安装前可取消更新。

- New · Track download progress and verification, and cancel before installation starts.

## v2.3.3

- 修复 · 无线手柄重新开机后可能持续显示电量暂不可用的问题。
- 优化 · 蓝牙手柄显示电量百分比，剩余 20% 及以下时提醒。无线接收器保留四档显示。

- Fixed · Battery status could remain unavailable after reconnecting a wireless controller.
- Improved · Bluetooth shows a percentage and alerts at 20% or below. Wireless adapters keep four battery levels.

## v2.3.2

- 修复 · 手柄已连接时，连接方式和电量偶尔显示为空。
- 新增 · 低电量悬浮提醒，可在首次引导中开启或关闭，在「常规设置」中调整间隔。

- Fixed · Connection and battery details could be blank while connected.
- New · Choose low battery alerts during setup and adjust the interval in General settings.

## v2.3.1

- 修复 · 部分弹窗操作后手柄可能失去响应的问题。
- 修复 · 手柄断线重连后可能丢失手动选择模式的问题。
- 优化 · 配置文件备份与异常恢复机制。
- 优化 · 首次使用引导及运行环境管理。
- 优化 · 提升程序整体稳定性。

- Fixed · The controller could stop responding after certain dialog interactions.
- Fixed · Reconnecting the controller could reset the manually selected mode.
- Improved · Settings backup and error recovery.
- Improved · First-run setup and runtime management.
- Improved · Overall application stability.

## v2.3.0

- 优化 · 统一弹窗、滚动条和托盘菜单的深浅主题
- 优化 · 调整下拉列表、复选框、滑块和快捷键编辑界面
- 修复 · 避免关机或重启时出现应用程序初始化错误

- Improved · Consistent light and dark dialogs, scrollbars and tray menus
- Improved · Refined dropdowns, checkboxes, sliders and shortcut editor
- Fixed · Prevent helper startup errors during shutdown and restart

## v2.2.3

- 修复 · 游戏退出后可能无法自动恢复电脑模式的问题
- 优化 · 驱动安装

- Fixed · Restore desktop mode when a game exits
- Improved · Driver installation

## v2.2.2

- 修复 · 开机自启动后，从托盘打开窗口时标题栏超出屏幕的问题
- 优化 · 界面随系统缩放比例、分辨率和显示器变化动态调整
- 优化 · 根据任务栏位置和桌面可用区域自动校正窗口位置

- Fixed · Keep the title bar visible when opening the window from the tray after sign-in
- Improved · Adjust the interface when display scaling, resolution or monitors change
- Improved · Reposition the window when the taskbar or available desktop area changes

