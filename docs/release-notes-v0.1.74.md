# Tessera 0.1.74

## Windows

Clipboard translation, summarization and rewriting now wait for slower AI replies. A timeout closes the loading dialog and shows a retry message. Closing the dialog discards late replies, so they cannot overwrite a newer result. AI chat also gets a fresh timeout when it moves between model and tool calls.

## 中文说明

修复剪贴板翻译、摘要和润色在 AI 响应较慢时过早失败、弹窗一直转圈的问题。后台长时间无响应时会结束等待并提示重试。关闭弹窗后，迟到的回复不会再次弹出或覆盖新结果。AI 对话在模型推理和工具调用之间切换时会重新计时。

已安装的用户请下载 **Tessera.Setup.exe**，免安装版请下载 **Tessera.exe**。安卓配套应用和自托管汇合点功能不变。
