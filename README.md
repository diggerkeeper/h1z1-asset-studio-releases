<p align="center"><img src="docs/images/hero.webp" alt="H1Z1 Asset Studio" width="100%"></p>

<p align="center"><b>English</b> &nbsp;·&nbsp; <a href="README.zh-CN.md">简体中文</a> &nbsp;·&nbsp; <a href="README.fr.md">Français</a></p>

<h2 align="center">Make a skin. See it on a survivor. Wear it in H1Z1.</h2>

<p align="center">A Windows workshop for H1Z1: King of the Kill skins: generate or paint them, dress a survivor with the game’s own shaders, then play them in the August 2017 client.</p>

<p align="center"><a href="https://github.com/diggerkeeper/h1z1-studio-hub/releases/latest"><b>Download with Studio Hub</b></a> &nbsp; / &nbsp; <a href="../../releases">All versions</a> &nbsp; / &nbsp; <a href="https://github.com/diggerkeeper/cranberry-skin-test-server">Cranberry Local server</a></p>

## Showroom

<p align="center"><img src="docs/images/en-showroom.webp" alt="Showroom" width="100%"></p>

Dress a survivor from hat to boots, backpack and weapon. The picture is drawn live with the shaders of your own H1Z1 installation, so metal, cloth and moving effects look the way the game draws them. Change the movement, the light and the background, or look at a vehicle from close up to 90 m away.

## Generate skin

<p align="center"><img src="docs/images/en-generate.webp" alt="Generate skin" width="100%"></p>

Pick a design, a material, a pattern or your own picture and see it on the weapon, garment or vehicle at once. Change colours, scale and layout, blend in a second material, and add a moving light with its own colour, speed and area.

## Items

<p align="center"><img src="docs/images/en-items.webp" alt="Items" width="100%"></p>

Every weapon, garment, helmet and vehicle paint, searchable by name or item ID. Studio shows the model and textures each one uses and opens it in Blender with its UVs in place.

## Also in Studio

| | |
| --- | --- |
| **Blender, both ways** | Open an item, edit it, drag the `.blend` back. Studio recognises it, converts the textures and builds the game files. |
| **One body is enough** | Make a garment for the male body; Studio fits the female version. |
| **Your own skins** | Rename, update in place, restore a backup, or export a skin as one `.zip` to share. |
| **UV editor** | Place artwork on the exact part of the texture and compare before and after. |
| **Play** | One button starts the local server and the game, already signed in. |
| **Your language and your PC** | English, 简体中文 and Français in full; 繁體中文, Deutsch, Español, Português, Русский, 日本語 and 한국어 for everyday use. Choose the graphics card, quality and frame rate. |

## Install

1. Download **[Studio Hub](https://github.com/diggerkeeper/h1z1-studio-hub/releases/latest)** and run it.
2. Choose a folder and press **Install**. Hub installs Studio and the Cranberry Local server, and keeps both up to date.
3. Press **Play**. The first time, the Cranberry launcher downloads the matching game client (about 14.6 GB).
4. In Studio, open the **Cranberry** page and follow **Get started** to set up the asset library.

[Blender](https://www.blender.org/) is only needed to edit models or paint by hand.

## Which file?

| You want | Download |
| --- | --- |
| Studio and the server, updated for you | [Studio Hub](https://github.com/diggerkeeper/h1z1-studio-hub/releases/latest) |
| Only the editor | `H1Z1AssetStudio-<version>.exe` from [the latest release](../../releases/latest); nothing to install |
| Only the test server | [Cranberry Local](https://github.com/diggerkeeper/cranberry-skin-test-server/releases/latest); extract the whole ZIP |

Every EXE has a `.sha256` file beside it. The programs are not signed, so Windows or an antivirus may warn about them. Compare the checksum before you run one:

```powershell
Get-FileHash -Algorithm SHA256 .\H1Z1AssetStudio-*.exe
```

## Legal

H1Z1 and its assets belong to their respective owners. Studio is an independent community project, not affiliated with or endorsed by them. It ships no game files: it works with your own installation.
