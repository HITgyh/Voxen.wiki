## Voxen for Windows · v0.4.0

Voxen captions audio from a selected Windows application and its child processes. Speech recognition and optional Chinese translation run locally.

Choose **Standard** for saved transcripts and export or [**Lite**](https://github.com/HITgyh/Voxen/wiki/Lite#english) for floating captions without saved history. The steps below describe Standard.

1. Download the x64 setup executable and SHA256SUMS.txt from [Releases](https://github.com/HITgyh/Voxen/releases/tag/v0.4.0). Verify the installer with PowerShell's `Get-FileHash`.
2. For translation, choose the Intel OpenMP download during interactive setup and review the license. Silent installation skips this step.
3. In Settings → Models, install the English speech model for English or the multilingual model for the other supported languages.
4. Play speech, select the application and spoken language, then start transcription. Use **Ctrl + Shift + O** to toggle floating subtitles.
5. To see Chinese subtitles, install the required translation models, enable translation and select Bilingual or Translation. Translation is off by default.

English, German and Spanish translate directly into Chinese. Japanese, Portuguese and French use English as an intermediate language. Simplified Chinese passes through unchanged. Korean supports transcription only.

Stop the session and open History to export TXT, SRT, VTT or JSON. Only final translations are saved.

[English README](https://github.com/HITgyh/Voxen/blob/v0.4.0/README.md) · [Report a problem](https://github.com/HITgyh/Voxen/issues) · [中文首页](https://github.com/HITgyh/Voxen/wiki/Home)
