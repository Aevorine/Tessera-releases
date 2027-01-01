# Tessera 0.1.72

## Windows

- Click the tray icon or press Ctrl+Alt+T to bring the window forward. Repeat in the foreground to hide it from the taskbar. Right-click for files, notes, devices and diagnostics. While locked, the latest navigation request waits for authentication.
- In professional mode, open Settings → Appearance. Drag the performance tiles into order and pause the 60-sample latency chart. Choose peak latency or the gap between P95 and the median. Hidden windows stop sampling.
- A portable update now waits for the desktop process to start and the backend to respond. A failed launch triggers recovery. Download scheduling leaves room for slower connections to catch up near the end.

## Android phones and tablets

Open a device’s sync graph to inspect the last 5, 10 or up to 30 observations. The updater defaults to the public release feed, verifies the official APK metadata and preserves progress during rotation. Android confirms installation.

## Downloads

- **Tessera.Setup.exe** upgrades an installed Windows copy. **Tessera.exe** is portable.
- **Tessera-CrossDevice-0.1.72.apk** is the Android companion.
- Three **Tessera-Rendezvous** archives are for self-hosting. **SHA256SUMS.txt** covers all six files.

## 中文说明

单击托盘或按 Ctrl+Alt+T 唤回窗口，前台再按一次隐藏。右键可快速打开文件管理器、笔记和诊断信息。专业模式的设置 → 外观支持拖动指标、暂停曲线、查看峰值和 P95 与中位数之差。免安装版更新增加后端响应检查和启动失败恢复。

手机和平板点设备右侧曲线查看同步耗时分布。更新默认使用公开发行仓库，下载校验通过后由系统确认安装。已安装 Windows 版请选 Tessera.Setup.exe，免安装版请选 Tessera.exe，Android 请选 APK。

[电脑指南](https://github.com/Aevorine/Tessera-releases/blob/main/docs/电脑端操作指南.md) · [安卓指南](https://github.com/Aevorine/Tessera-releases/blob/main/docs/安卓端操作指南.md)
