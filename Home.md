# Voxen 使用指南

> [稳定版 v0.4.1](https://github.com/HITgyh/Voxen/releases/tag/v0.4.1) · [测试版 v0.5.0-beta.1](https://github.com/HITgyh/Voxen/releases/tag/v0.5.0-beta.1) · [麦克风使用指南](https://github.com/HITgyh/Voxen/wiki/Microphone-Beta)。麦克风输入仅在 Beta 中开放。

Voxen 为 Windows 上正在播放声音的应用生成实时字幕。你可以只看原文，也可以让中文译文跟着说话进度更新。语音识别和翻译都在本机完成。

[安装 v0.4.1](https://github.com/HITgyh/Voxen/wiki/Installation) · [第一次使用](https://github.com/HITgyh/Voxen/wiki/Quick-Start) · [常见问题](https://github.com/HITgyh/Voxen/wiki/Troubleshooting) · [English](https://github.com/HITgyh/Voxen/wiki/English)

## 选择版本

| 版本 | 适合场景 | 下载 |
| --- | --- | --- |
| [标准版](https://github.com/HITgyh/Voxen/wiki/Quick-Start) | 实时转录、历史查询、导出字幕 | [标准版安装包](https://github.com/HITgyh/Voxen/releases/download/v0.4.1/Voxen_0.4.1_x64-setup.exe) |
| [Lite 版](https://github.com/HITgyh/Voxen/wiki/Lite) | 只看浮动字幕，不保存转录历史 | [Lite 安装包](https://github.com/HITgyh/Voxen/releases/download/v0.4.1/Voxen-Lite_0.4.1_x64-setup.exe) |

两个版本共用默认模型目录，设置独立。建议一次运行一个版本，避免全局快捷键冲突。下载后请核对 [SHA256SUMS.txt](https://github.com/HITgyh/Voxen/releases/download/v0.4.1/SHA256SUMS.txt) 中对应的一行。

![Voxen 浮动字幕](https://raw.githubusercontent.com/HITgyh/Voxen/v0.4.1/docs/images/floating-subtitles.png)

## 按任务查找

| 我想做什么 | 从哪里开始 |
| --- | --- |
| 看英文视频，显示中英字幕 | [第一次使用](https://github.com/HITgyh/Voxen/wiki/Quick-Start) |
| 听日语、法语或韩语，确认要下载哪些模型 | [语言与模型](https://github.com/HITgyh/Voxen/wiki/Models) |
| 了解为什么译文会在说话时变化 | [实时中文翻译](https://github.com/HITgyh/Voxen/wiki/Translation) |
| 调整字号、保持置顶、暂停跟随 | [浮动字幕与快捷键](https://github.com/HITgyh/Voxen/wiki/Subtitles) |
| 把会议转录导入视频编辑器 | [历史与导出](https://github.com/HITgyh/Voxen/wiki/Export) |
| 确认捕获范围和本地保存内容 | [隐私与数据](https://github.com/HITgyh/Voxen/wiki/Privacy) |

本指南对应 **v0.4.1**。遇到可重复的问题，请先查看[排查步骤](https://github.com/HITgyh/Voxen/wiki/Troubleshooting)，再到 [GitHub Issues](https://github.com/HITgyh/Voxen/issues) 反馈。

## v0.4.1 有哪些变化？

标准版启动后直接进入实时转录。两版都能通过输入电平判断是否收到声音，重连期间也能停止转录。看双语视频时，可以试试[字幕样式与无语音隐藏](https://github.com/HITgyh/Voxen/wiki/Subtitles)。

[历次更新](https://github.com/HITgyh/Voxen/wiki/Versions) · [开发日志](https://github.com/HITgyh/Voxen/blob/master/开发日志.md)
