# Tessera 0.1.73

## Windows

Windows Hello fingerprint unlock is back. Version 0.1.72 could detect the fingerprint reader but omitted the WinRT components needed to check Windows Hello availability. This hid the unlock option even for a linked vault. Install the update and reopen Tessera. Existing bindings are preserved.

Both the installer and portable edition include the fix. Windows builds now stop if the required WinRT components are missing. Windows Hello still handles verification.

## 中文说明

修复 Windows 版指纹解锁入口消失的问题。0.1.72 能识别指纹传感器，但缺少检测 Windows Hello 可用性所需的组件，导致已经绑定的金库也不显示指纹选项。更新后重新打开 Tessera 即可，原有绑定有效时无需重绑。

已安装的用户请下载 **Tessera.Setup.exe**，免安装版请下载 **Tessera.exe**。两个版本均包含修复。安卓配套应用和自托管汇合点随版本发布，功能不变。
