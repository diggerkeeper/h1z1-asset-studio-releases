<p align="center"><img src="docs/images/downloads.svg" width="100%" alt="H1Z1 Asset Studio · Windows x64"></p>

<p align="center"><a href="README.md">English</a> &nbsp;·&nbsp; <a href="README.zh-CN.md">简体中文</a> &nbsp;·&nbsp; <b>Français</b></p>

<h2 align="center">Installer Studio et Cranberry Local</h2>

<p align="center">Créez une apparence dans Blender, importez-la dans Studio puis essayez-la dans H1Z1. Studio Hub installe les deux applications et vérifie les mises à jour à chaque lancement.</p>

<p align="center"><a href="https://github.com/diggerkeeper/h1z1-asset-studio-releases/releases/tag/hub-v1.0.0"><b>Obtenir Studio Hub</b></a> &nbsp; / &nbsp; <a href="https://github.com/diggerkeeper/h1z1-asset-studio-releases/releases">Toutes les versions</a> &nbsp; / &nbsp; <a href="https://github.com/diggerkeeper/cranberry-skin-test-server/blob/main/README.fr.md">Cranberry Local</a></p>

---

## Première installation

1. Ouvrez [Studio Hub 1.0.0](https://github.com/diggerkeeper/h1z1-asset-studio-releases/releases/tag/hub-v1.0.0). Sous **Assets**, téléchargez `H1Z1StudioHub-1.0.0.exe` et le fichier `.sha256` associé.
2. Vérifiez le fichier comme indiqué ci-dessous. Lancez Hub, choisissez un dossier et cliquez sur **Installer**. Aucun jeton GitHub n’est requis.
3. Cliquez sur **Jouer** pour ouvrir Cranberry. Au premier lancement, installez le client d’août 2017 ou sélectionnez une installation compatible.

## Quel fichier choisir ?

| Besoin | Téléchargement |
| --- | --- |
| Installer les deux applications et gérer les mises à jour | [Studio Hub](https://github.com/diggerkeeper/h1z1-asset-studio-releases/releases?q=hub-v) · `hub-v*` |
| Utiliser uniquement l’éditeur | [Asset Studio](https://github.com/diggerkeeper/h1z1-asset-studio-releases/releases/tag/v0.49.104) · `H1Z1AssetStudio-0.49.104.exe` |
| Tester une création en local | [Cranberry Local](https://github.com/diggerkeeper/cranberry-skin-test-server/releases/latest) · extraire toute l’archive ZIP |

## Vérifier le fichier

Dans le dossier de téléchargement, exécutez la commande suivante avec PowerShell. Comparez le résultat à la valeur du fichier `.sha256` associé. Cette vérification porte uniquement sur l’intégrité du fichier. Si les valeurs diffèrent ou si votre antivirus émet une alerte, examinez le problème avant de lancer le programme.

```powershell
Get-FileHash -Algorithm SHA256 .\H1Z1StudioHub-1.0.0.exe
```
