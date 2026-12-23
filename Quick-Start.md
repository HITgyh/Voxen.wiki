> 本页适用于标准版。[Lite 使用指南](https://github.com/HITgyh/Voxen/wiki/Lite)

> [稳定版 v0.4.1](https://github.com/HITgyh/Voxen/releases/tag/v0.4.1) · [测试版 v0.5.0-beta.1](https://github.com/HITgyh/Voxen/releases/tag/v0.5.0-beta.1) · [麦克风使用指南](https://github.com/HITgyh/Voxen/wiki/Microphone-Beta)。麦克风输入仅在 Beta 中开放。

## 用英文视频试一次中英字幕

1. 在浏览器或播放器中播放一段有清晰英语对白的视频，保持声音开启。
2. 打开 Voxen 的 **设置 → 模型**。阅读模型许可，下载英语识别模型和英语 → 中文翻译模型，等待校验和初始化完成。只看英语时可跳过翻译模型。
3. 返回 **实时转录**（标准版默认打开此页），选择正在播放声音的应用，将识别语言设为英语。界面可以继续使用中文。
4. 开启中文翻译，把字幕显示模式设为 **双语**，开始转录。
5. 打开浮动字幕。英文会先出现，中文随后更新。说完一句后，在实时转录中查看已确认的文本。
6. 停止转录，打开[历史记录](https://github.com/HITgyh/Voxen/wiki/Export)查看或导出本次会话。

![实时转录](https://raw.githubusercontent.com/HITgyh/Voxen/v0.4.1/docs/images/live-transcript.png)

**检查音源**　开始转录后观察输入电平。若一直没有变化，先确认播放器未静音，再刷新音源并重新选择应用。　暂停视频，等正在处理的语句结束后再恢复播放。如果字幕跟着其他声音变化，请检查所选应用。浏览器的多个标签页可能共用同一进程树，测试时可先静音其他标签页。

[没有字幕或只有英文？](https://github.com/HITgyh/Voxen/wiki/Troubleshooting)
