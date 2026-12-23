## 安装 Windows 版

> [稳定版 v0.4.1](https://github.com/HITgyh/Voxen/releases/tag/v0.4.1) · [测试版 v0.5.0-beta.1](https://github.com/HITgyh/Voxen/releases/tag/v0.5.0-beta.1) · [麦克风使用指南](https://github.com/HITgyh/Voxen/wiki/Microphone-Beta)。麦克风输入仅在 Beta 中开放。

建议使用已验证的 Windows 11 x64 环境。语音识别支持 NVIDIA CUDA 加速，也可使用 CPU。翻译使用 CPU。安装和首次下载模型时请保持联网。

1. 打开 [v0.4.1 下载页](https://github.com/HITgyh/Voxen/releases/tag/v0.4.1)，选择标准版 **Voxen_0.4.1_x64-setup.exe** 或 Lite 版 **Voxen-Lite_0.4.1_x64-setup.exe**，并下载 **SHA256SUMS.txt**。Source code 是源码压缩包。
2. 在下载目录打开 PowerShell，运行下方命令。将结果与校验文件中同名安装包的 SHA-256 逐位比较。若不一致，请停止安装并重新下载。
3. 运行安装包，按当前用户安装。需要中文翻译时，在 Intel OpenMP 下载提示中选择 **是**，阅读并接受许可后完成下载。静默安装会跳过此步骤。
4. 从开始菜单启动 Voxen，标准版进入 **设置 → 模型**，Lite 版点击 **模型管理**。安装包不含语音识别和翻译模型，请按[语言对照表](https://github.com/HITgyh/Voxen/wiki/Models)下载。

```powershell
 # 只运行所选版本对应的命令
Get-FileHash .\Voxen_0.4.1_x64-setup.exe -Algorithm SHA256
Get-FileHash .\Voxen-Lite_0.4.1_x64-setup.exe -Algorithm SHA256
```

若 Windows 拦截安装，请核对下载来源及校验值，参阅[签名与 SmartScreen 说明](https://github.com/HITgyh/Voxen/blob/v0.4.1/docs/CODE_SIGNING_AND_SMARTSCREEN.md)。请保持系统安全保护开启。

**下一步** → [用一段英文视频测试字幕](https://github.com/HITgyh/Voxen/wiki/Quick-Start)
