<p align="center"><img src="docs/images/hero.webp" alt="H1Z1 Asset Studio" width="100%"></p>

<p align="center"><a href="README.md">English</a> &nbsp;·&nbsp; <a href="README.zh-CN.md">简体中文</a> &nbsp;·&nbsp; <b>Français</b></p>

<h2 align="center">Créez une apparence, essayez-la, portez-la dans H1Z1</h2>

<p align="center">Un atelier Windows pour les apparences de H1Z1: King of the Kill : générez-les ou peignez-les, habillez un survivant avec les shaders du jeu, puis jouez avec dans le client d’août 2017.</p>

<p align="center"><a href="https://github.com/diggerkeeper/h1z1-studio-hub/releases/latest"><b>Télécharger avec Studio Hub</b></a> &nbsp; / &nbsp; <a href="../../releases">Toutes les versions</a> &nbsp; / &nbsp; <a href="https://github.com/diggerkeeper/cranberry-skin-test-server/blob/main/README.fr.md">Serveur Cranberry Local</a></p>

## Cabine d’essayage

<p align="center"><img src="docs/images/fr-showroom.webp" alt="Cabine d’essayage" width="100%"></p>

Habillez un survivant du chapeau aux chaussures, avec sac et arme. L’image est calculée en direct avec les shaders de votre installation de H1Z1 : métal, tissu et effets animés apparaissent comme dans le jeu. Changez le mouvement, la lumière et le fond, ou regardez un véhicule de tout près jusqu’à 90 m.

## Générer une apparence

<p align="center"><img src="docs/images/fr-generate.webp" alt="Générer une apparence" width="100%"></p>

Choisissez un modèle, une matière, un motif ou votre propre image et voyez aussitôt le résultat sur l’arme, le vêtement ou le véhicule. Réglez couleurs, échelle et composition, mélangez une seconde matière et ajoutez une lumière animée avec sa couleur, sa vitesse et sa zone.

## Objets

<p align="center"><img src="docs/images/fr-items.webp" alt="Objets" width="100%"></p>

Toutes les armes, tenues, casques et peintures de véhicules, à rechercher par nom ou identifiant. Studio indique le modèle et les textures utilisés, puis ouvre l’objet dans Blender avec ses UV.

## Et aussi

| | |
| --- | --- |
| **Aller-retour avec Blender** | Ouvrez un objet, modifiez-le, redéposez le `.blend`. Studio le reconnaît, convertit les textures et construit les fichiers du jeu. |
| **Un seul corps suffit** | Créez le vêtement sur le corps masculin ; Studio ajuste la version féminine. |
| **Vos apparences** | Renommez, mettez à jour sur place, restaurez une sauvegarde ou exportez un `.zip` à partager. |
| **Éditeur UV** | Placez un visuel au bon endroit de la texture et comparez avant et après. |
| **Jouer** | Un bouton lance le serveur local et le jeu, déjà connecté. |
| **Votre langue, votre PC** | Français, English et 简体中文 complets ; 繁體中文, Deutsch, Español, Português, Русский, 日本語 et 한국어 pour l’usage courant. Choisissez la carte graphique, la qualité et la fréquence d’images. |

## Installation

1. Téléchargez **[Studio Hub](https://github.com/diggerkeeper/h1z1-studio-hub/releases/latest)** et lancez-le.
2. Choisissez un dossier et cliquez sur **Installer**. Hub installe Studio et le serveur Cranberry Local, puis les tient à jour.
3. Cliquez sur **Jouer**. La première fois, le lanceur Cranberry télécharge le client correspondant (environ 14,6 Go).
4. Dans Studio, ouvrez la page **Cranberry** et suivez **Démarrer** pour préparer la bibliothèque.

[Blender](https://www.blender.org/) ne sert qu’à modifier les modèles ou à peindre à la main.

## Quel fichier choisir ?

| Vous voulez | Téléchargement |
| --- | --- |
| Studio et le serveur, mis à jour pour vous | [Studio Hub](https://github.com/diggerkeeper/h1z1-studio-hub/releases/latest) |
| Seulement l’éditeur | `H1Z1AssetStudio-<version>.exe` dans [la dernière version](../../releases/latest), sans installation |
| Seulement le serveur de test | [Cranberry Local](https://github.com/diggerkeeper/cranberry-skin-test-server/releases/latest) ; extrayez tout le ZIP |

Chaque EXE est accompagné d’un fichier `.sha256`. Les programmes ne sont pas signés : Windows ou un antivirus peut afficher un avertissement. Comparez la somme de contrôle avant de les lancer :

```powershell
Get-FileHash -Algorithm SHA256 .\H1Z1AssetStudio-*.exe
```

## Mentions légales

H1Z1 et ses ressources appartiennent à leurs propriétaires respectifs. Studio est un projet communautaire indépendant, sans lien avec eux ni approbation de leur part. Aucun fichier du jeu n’est fourni : Studio utilise votre propre installation.
