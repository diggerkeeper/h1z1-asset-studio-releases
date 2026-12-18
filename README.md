<p align="center"><img src="docs/images/downloads.svg" width="100%" alt="H1Z1 Asset Studio · Windows x64"></p>

<p align="center"><b>English</b> &nbsp;·&nbsp; <a href="README.zh-CN.md">简体中文</a> &nbsp;·&nbsp; <a href="README.fr.md">Français</a></p>

<h2 align="center">Install Studio and Cranberry Local</h2>

<p align="center">Create a skin in Blender, bring it back into Studio and try it on in H1Z1. Studio Hub installs both Windows apps and checks for updates at launch.</p>

<p align="center"><a href="https://github.com/diggerkeeper/h1z1-asset-studio-releases/releases/tag/hub-v1.0.0"><b>Get Studio Hub</b></a> &nbsp; / &nbsp; <a href="https://github.com/diggerkeeper/h1z1-asset-studio-releases/releases">All releases</a> &nbsp; / &nbsp; <a href="https://github.com/diggerkeeper/cranberry-skin-test-server">Cranberry Local</a></p>

---

## First install

1. Open [Studio Hub 1.0.0](https://github.com/diggerkeeper/h1z1-asset-studio-releases/releases/tag/hub-v1.0.0). Under **Assets**, download `H1Z1StudioHub-1.0.0.exe` and its matching `.sha256` file.
2. Verify the file below, run Hub, choose a folder and click **Install**. No GitHub token is required.
3. Select **Play** to open Cranberry. On first launch, install the August 2017 client or select a compatible installation.

## Which file do I need?

| Task | Download |
| --- | --- |
| Install both apps and manage updates | [Studio Hub](https://github.com/diggerkeeper/h1z1-asset-studio-releases/releases?q=hub-v) · `hub-v*` |
| Run the editor on its own | [Asset Studio](https://github.com/diggerkeeper/h1z1-asset-studio-releases/releases/tag/v0.49.104) · `H1Z1AssetStudio-0.49.104.exe` |
| Test a skin on this PC | [Cranberry Local](https://github.com/diggerkeeper/cranberry-skin-test-server/releases/latest) · extract the full ZIP |

## Verify the download

Run this in PowerShell in your download folder. Compare the result with the value in the matching `.sha256` file. A match checks file integrity only. If the values differ or antivirus flags the file, stop and investigate before running it.

```powershell
Get-FileHash -Algorithm SHA256 .\H1Z1StudioHub-1.0.0.exe
```
