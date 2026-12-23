# 麦克风转录 · v0.5.0-beta.1

[稳定版 v0.4.1](https://github.com/HITgyh/Voxen/releases/tag/v0.4.1) · [测试版 v0.5.0-beta.1](https://github.com/HITgyh/Voxen/releases/tag/v0.5.0-beta.1) · [麦克风使用指南](https://github.com/HITgyh/Voxen/wiki/Microphone-Beta)

标准版和 Lite 的 Beta 均可选择麦克风输入，默认使用应用音频。请为每个版本和渠道保留独立安装目录。

## 选择和安装

需要历史记录、编辑或导出时下载 Voxen-Beta，使用浮动字幕时可以选择 Voxen-Lite-Beta。核对同一发布页的 SHA256SUMS.txt。设置和历史与稳定版隔离，模型文件可以共用。请勿删除其他版本仍在使用的模型。

## 第一次转录

1. 在 Windows 隐私设置中允许桌面应用使用麦克风。请在获得参与者同意后采集。
2. 打开主窗口，将应用音频切换为麦克风，确认输入设备并授权。一次只能使用一个音源。
3. 测试音量最多持续 5 秒，不会转录。选择识别语言，在模型管理中确认许可并安装对应模型。
4. 点击开始转录。需要中文字幕时请先完成安装程序里的可选联网运行库安装，再下载翻译模型并开启翻译。
5. 查看托盘状态。关闭到托盘可能继续采集，离开或切换设备前请点击停止。标准版历史可能包含设备名，Lite 不保存转录历史。

## 遇到问题

- 无设备或音量为零时，检查 Windows 权限、输入音量和物理静音开关，刷新后重新选择。
- 启动按钮不可用时，查看窗口提示，核对音源、授权和识别模型。
- 拔插设备或蓝牙断开后，请先停止，重新连接并刷新，确认输入后再启动。
- 蓝牙、休眠恢复、长时间运行仍需实测。反馈时请注明版本、设备类型和复现步骤，隐去私人转录内容。

## English

## Microphone input for Standard and Lite

This Windows x64 preview adds single-device microphone transcription. [v0.4.1](https://github.com/HITgyh/Voxen/releases/tag/v0.4.1) remains the stable release.

| Installer | Choose it for |
| --- | --- |
| Voxen-Beta_0.5.0-beta.1_x64-setup.exe | Live Transcript, saved history and export |
| Voxen-Lite-Beta_0.5.0-beta.1_x64-setup.exe | Compact controls and floating subtitles without transcript history |

Check your installer against SHA256SUMS.txt. Use separate installation directories. Settings and history are isolated from stable builds. Model files can be shared.

1. Choose **Microphone · Beta**, select one input and confirm access. Application audio remains the default.
2. Check the level for up to five seconds without transcribing, then start transcription separately. Lite keeps the start/stop control visible. The Standard translation panel now wraps long text.
3. Use **Stop** before changing inputs or leaving the microphone. Closing to the tray can keep capture active. Standard history can include the device name.

Models are separate downloads. For optional Chinese translation, enable the online runtime setup during installation and install the translation models. Please report device disconnects, Bluetooth issues or long-session problems with the edition and device type. Avoid posting private transcripts.
