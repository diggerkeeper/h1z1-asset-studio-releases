<p align="center"><img src="docs/images/hero.webp" alt="H1Z1 Asset Studio" width="100%"></p>

<p align="center"><a href="README.md">English</a> &nbsp;·&nbsp; <b>简体中文</b> &nbsp;·&nbsp; <a href="README.fr.md">Français</a></p>

<h2 align="center">做一张皮肤，穿在人物身上看，再进 H1Z1 里玩</h2>

<p align="center">H1Z1: King of the Kill 的 Windows 皮肤工坊：生成或手绘皮肤，用游戏自己的着色器给人物试穿，再到 2017 年 8 月版客户端里实战。</p>

<p align="center"><a href="https://github.com/diggerkeeper/h1z1-studio-hub/releases/latest"><b>用 Studio Hub 下载</b></a> &nbsp; / &nbsp; <a href="../../releases">全部版本</a> &nbsp; / &nbsp; <a href="https://github.com/diggerkeeper/cranberry-skin-test-server/blob/main/README.zh-CN.md">Cranberry Local 服务器</a></p>

## 展示区

<p align="center"><img src="docs/images/zh-showroom.webp" alt="展示区" width="100%"></p>

从帽子到鞋、背包和武器，给人物搭一整套。画面用你自己电脑上 H1Z1 的着色器实时渲染，金属、布料和流动特效都按游戏的方式显示。动作、光照和背景随便换，载具可以从近处一直看到 90 米外。

## 生成皮肤

<p align="center"><img src="docs/images/zh-generate.webp" alt="生成皮肤" width="100%"></p>

选一个设计、素材、花纹，或者用自己的图片，马上就能看到它在武器、衣服或载具上的样子。颜色、大小和构图都能调，可以叠加第二种素材，还能加上流光特效，自己定颜色、速度和部位。

## 物品

<p align="center"><img src="docs/images/zh-items.webp" alt="物品" width="100%"></p>

所有武器、衣服、头盔和载具涂装，按名称或物品 ID 搜索。Studio 会显示每件物品用的模型和贴图，并连同 UV 一起在 Blender 里打开。

## 还能做什么

| | |
| --- | --- |
| **和 Blender 来回编辑** | 打开物品，改完把 `.blend` 拖回来。Studio 会识别物品、转换贴图并生成游戏文件。 |
| **只做一个体型** | 衣服只按男性身体做，女性版本由 Studio 适配。 |
| **管理自己的皮肤** | 改名、原地更新、恢复备份，或导出成一个 `.zip` 分享。 |
| **UV 编辑器** | 把图案放到贴图的准确位置，对比修改前后。 |
| **开始游戏** | 一个按钮启动本地服务器和游戏，并自动登录。 |
| **语言和性能** | 简体中文、English、Français 完整支持；繁體中文、Deutsch、Español、Português、Русский、日本語、한국어 覆盖常用界面。可以选择显卡、画质和帧率。 |

## 安装

1. 下载并运行 **[Studio Hub](https://github.com/diggerkeeper/h1z1-studio-hub/releases/latest)**。
2. 选择安装位置，点 **安装**。Hub 会装好 Studio 和 Cranberry Local 服务器，之后负责更新。
3. 点 **开始游戏**。第一次会由 Cranberry 启动器下载对应的游戏客户端（约 14.6 GB）。
4. 在 Studio 里打开 **Cranberry** 页，按 **开始使用** 准备资源库。

只有改模型或手绘贴图时才需要 [Blender](https://www.blender.org/)。

## 该下载哪个？

| 需求 | 下载 |
| --- | --- |
| Studio 和服务器一起装，自动更新 | [Studio Hub](https://github.com/diggerkeeper/h1z1-studio-hub/releases/latest) |
| 只要编辑器 | [最新版本](../../releases/latest) 里的 `H1Z1AssetStudio-<版本>.exe`，不用安装 |
| 只要测试服务器 | [Cranberry Local](https://github.com/diggerkeeper/cranberry-skin-test-server/releases/latest)，完整解压 ZIP |

每个 EXE 旁边都有 `.sha256` 文件。程序没有数字签名，Windows 或杀毒软件可能会提示，运行前可以核对校验值：

```powershell
Get-FileHash -Algorithm SHA256 .\H1Z1AssetStudio-*.exe
```

## 法律声明

H1Z1 及其资源归各自的权利人所有。Studio 是独立的社区项目，与权利人没有关联，也未获其认可。Studio 不附带任何游戏文件，只使用你自己安装的游戏。
