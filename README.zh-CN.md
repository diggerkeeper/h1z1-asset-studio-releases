<p align="center"><img src="docs/images/downloads.svg" width="100%" alt="H1Z1 Asset Studio · Windows x64"></p>

<p align="center"><a href="README.md">English</a> &nbsp;·&nbsp; <b>简体中文</b> &nbsp;·&nbsp; <a href="README.fr.md">Français</a></p>

<h2 align="center">安装 Studio 和 Cranberry Local</h2>

<p align="center">在 Blender 中编辑皮肤，拖回 Studio，再进游戏试穿。Studio Hub 一次安装编辑器与本地服务器，每次启动时检查更新。</p>

<p align="center"><a href="https://github.com/diggerkeeper/h1z1-asset-studio-releases/releases/tag/hub-v1.0.0"><b>下载 Studio Hub</b></a> &nbsp; / &nbsp; <a href="https://github.com/diggerkeeper/h1z1-asset-studio-releases/releases">全部版本</a> &nbsp; / &nbsp; <a href="https://github.com/diggerkeeper/cranberry-skin-test-server/blob/main/README.zh-CN.md">Cranberry Local</a></p>

---

## 首次安装

1. 打开 [Studio Hub 1.0.0](https://github.com/diggerkeeper/h1z1-asset-studio-releases/releases/tag/hub-v1.0.0)，在 **Assets** 下下载 `H1Z1StudioHub-1.0.0.exe` 和同名的 `.sha256` 文件。
2. 按下方说明校验文件，运行 Hub，选择安装目录，点击 **安装**。无需 GitHub 令牌。
3. 点击 **开始游戏** 打开 Cranberry。第一次启动时，安装 2017 年 8 月版客户端，或选择已有的兼容客户端。

## 该下载哪个文件？

| 需求 | 下载 |
| --- | --- |
| 一次安装两个应用并管理更新 | [Studio Hub](https://github.com/diggerkeeper/h1z1-asset-studio-releases/releases?q=hub-v) · `hub-v*` |
| 只运行编辑器 | [Asset Studio](https://github.com/diggerkeeper/h1z1-asset-studio-releases/releases/tag/v0.49.104) · `H1Z1AssetStudio-0.49.104.exe` |
| 单独在本机测试皮肤 | [Cranberry Local](https://github.com/diggerkeeper/cranberry-skin-test-server/releases/latest) · 完整解压 ZIP |

## 校验下载文件

在下载目录打开 PowerShell，运行下方命令，将结果与同名 `.sha256` 文件中的值对比。哈希一致只能确认文件完整性。若结果不同或杀毒软件报警，请先停止运行并排查。

```powershell
Get-FileHash -Algorithm SHA256 .\H1Z1StudioHub-1.0.0.exe
```
