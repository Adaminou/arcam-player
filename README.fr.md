[English](README.md) · **Français**

<p align="center">
  <img src="docs/assets/hero.fr.webp" alt="Arcam Player : la galerie de clips, et un clip en cours de découpe" width="100%">
</p>

<!-- Les badges viennent de img.shields.io. L'aperçu local de Claude Desktop peut les masquer, GitHub les affiche. -->
<p align="center">
  <a href="https://github.com/Adaminou/arcam-player/releases/latest"><img src="https://img.shields.io/github/v/release/Adaminou/arcam-player?style=flat-square&label=version&color=41b8ff&labelColor=16161a" alt="Dernière version"></a>
  <a href="https://apps.microsoft.com/detail/9PM9BZPB1SM7"><img src="https://img.shields.io/badge/Microsoft_Store-t%C3%A9l%C3%A9charger-41b8ff?style=flat-square&amp;labelColor=16161a&amp;logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI2ZmZiI%2BPHBhdGggZmlsbC1ydWxlPSJldmVub2RkIiBkPSJNOCA2VjQuNUEyLjUgMi41IDAgMCAxIDEwLjUwMCAyaDNBMi41MDAgMi41MDAgMCAwIDEgMTYgNC41MDBWNmg1djEyLjUwMEEyLjUwMCAyLjUwMCAwIDAgMSAxOC41MDAgMjFoLTEzQTIuNTAwIDIuNTAwIDAgMCAxIDMgMTguNTAwVjZabTEuODAwIDBoNC40MDBWNC41MDBhLjcuNyAwIDAgMC0uNy0uN2gtM2EuNy43IDAgMCAwLS43LjdaTTcuNzAwIDkuMjAwdjMuOTAwaDMuOTAwVjkuMjAwWm00LjcwMCAwdjMuOTAwaDMuOTAwVjkuMjAwWm0tNC43MDAgNC43MDB2My45MDBoMy45MDB2LTMuOTAwWm00LjcwMCAwdjMuOTAwaDMuOTAwdi0zLjkwMFoiLz48L3N2Zz4%3D" alt="Télécharger sur le Microsoft Store"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-41b8ff?style=flat-square&labelColor=16161a" alt="Windows 10 et 11">
  <a href="https://www.virustotal.com/gui/file/2decdf5fc95b18b4ef364799488ee72812fe08ea55634bf665ca999711f9b6d3"><img src="https://img.shields.io/badge/VirusTotal-rapport-41b8ff?style=flat-square&labelColor=16161a&logo=virustotal&logoColor=white" alt="Rapport VirusTotal"></a>
</p>

<p align="center">
  <b><a href="https://github.com/Adaminou/arcam-player/releases/latest">Télécharger pour Windows</a></b>
  &nbsp;·&nbsp; <a href="#installation">Installation</a>
  &nbsp;·&nbsp; <a href="#sécurité">Sécurité</a>
  &nbsp;·&nbsp; <a href="#raccourcis">Raccourcis</a>
</p>

Arcam Player lit les clips enregistrés avec Radeon ReLive, Medal, ShadowPlay ou la Xbox Game Bar (tout logiciel de capture de clip). Il les affiche dans une seule galerie, regroupés par jeu, et permet d'éditer un clip ou de l'exporter facilement sans passer par un logiciel de montage. L'application est pour le moment en français et en anglais seulement.

## Fonctions

<p align="center">
  <img src="docs/assets/gallery.fr.webp" alt="Galerie de clips : ReLive, Medal, ShadowPlay et Game Bar, regroupés par jeu" width="49%">
  <img src="docs/assets/edit.fr.webp" alt="Éditer un clip : couper, rogner, pivoter, ajouter un fondu ou ajuster le son" width="49%">
</p>
<p align="center">
  <img src="docs/assets/export.fr.webp" alt="Export pour Discord : MP4 compressé (moins de 10 Mo) ou GIF, avec copie directe possible" width="49%">
  <img src="docs/assets/cleanup.fr.webp" alt="Nettoyer : libérer de l'espace en triant par taille, doublons, fichiers illisibles, etc" width="49%">
</p>
<p align="center">
  <img src="docs/assets/pen.fr.webp" alt="Crayon : pointer des zones clés pendant la lecture des clips" width="49%">
  <img src="docs/assets/themes.fr.webp" alt="Thèmes : Système, Sombre ou le thème dédié Arcam, avec différentes couleurs d'accent" width="49%">
</p>

Un clip modifié est exporté dans un nouveau fichier et l'original reste intact

**Aussi dans le lecteur**

- Vitesse de 0,25x à 2x
- Zoom intégré
- Mode PiP
- Volume booster
- Albums et système de tri

… ainsi que d'autres options

## Installation

1. Télécharger `ArcamPlayer-Setup-x.y.z.exe` depuis la [dernière version](https://github.com/Adaminou/arcam-player/releases/latest).
2. Lancer le fichier. L'installation ne concerne que votre compte Windows, elle ne demande donc pas de droits d'administrateur.
3. Windows peut afficher « Windows a protégé votre ordinateur », car l'application n'est (pour l'instant) pas signée. Choisir **Informations complémentaires**, puis **Exécuter quand même**. (Vérifiez la sécurité au point [Sécurité](#sécurité))

Arcam Player demande Windows 10 (version 2004) ou plus récent, en 64 bits, et ouvre les fichiers `.mp4`, `.m4v` et `.mov`. Pour mettre à jour, lancer le nouveau Setup par-dessus l'ancienne version. Les réglages sont conservés.

## Sécurité

L'installateur n'est pas signé : Windows ne peut pas dire qui l'a créé. Le fichier téléchargé peut être comparé à ces valeurs :

| Fichier | SHA-256 | VirusTotal | Microsoft Defender |
|---|---|---|---|
| `ArcamPlayer-Setup-1.0.12.exe` (installateur) | `2decdf5fc95b18b4ef364799488ee72812fe08ea55634bf665ca999711f9b6d3` | [Rapport](https://www.virustotal.com/gui/file/2decdf5fc95b18b4ef364799488ee72812fe08ea55634bf665ca999711f9b6d3) | Aucune menace détectée le 28 décembre 2026 |
| `ArcamPlayer.exe` (application installée) | `778df590a27bb7d88c8329cfc83f894b73b48af4fb04ca72b8d9bad95e1311b4` | [Rapport](https://www.virustotal.com/gui/file/778df590a27bb7d88c8329cfc83f894b73b48af4fb04ca72b8d9bad95e1311b4) | Aucune menace détectée le 28 décembre 2026 |

Dans PowerShell, depuis le dossier du téléchargement :

```powershell
Get-FileHash .\ArcamPlayer-Setup-1.0.12.exe -Algorithm SHA256
```

<details>
<summary>Analyse Microsoft Defender</summary>

<br>

<img src="docs/assets/defender-scan.png" alt="Analyse de l'installateur par Microsoft Defender" width="100%">

L'installateur et l'application 1.0.12 ont été analysés avec les définitions 1.467.208.0. Pour analyser votre copie, clic droit sur le fichier, puis **Analyser avec Microsoft Defender**.

</details>

Arcam Player tourne en local et ne collecte donc aucune donnée. Vos clips ne sont jamais publiés en ligne et aucune recherche de mise à jour automatique n'est effectuée : GitHub est contacté seulement quand vous cliquez sur « Vérifier » dans les Paramètres. S'il manque à Windows l'extension nécessaire pour lire un clip, l'application peut ouvrir sa page dans le Microsoft Store. La désinstallation se fait depuis les paramètres Windows.

## Raccourcis

<details>
<summary>Raccourcis clavier</summary>

<br>

| Touche | Action | Touche | Action |
|---|---|---|---|
| `Espace` / `K` | Lecture / pause | `F` | Favori |
| `←` `→` | Reculer / avancer de 5 s | `Suppr` | Mettre à la Corbeille |
| `J` `L` | Reculer / avancer de 10 s | `Ctrl+Z` | Restaurer le clip |
| `,` `.` | Image précédente / suivante | `Ctrl+C` | Copier |
| `I` `O` | Début / fin de la coupe | `S` | Capture d'image |
| `↑` `↓` | Volume | `D` | Crayon |
| `M` | Muet | `P` | Mini-lecteur (PiP) |
| `F11` | Plein écran | `R` | Pivoter |

La plupart se changent dans **Paramètres > Raccourcis**.

</details>

## Développement

<details>
<summary>Technologies et commandes de build</summary>

<br>

C# et WinUI 3 sur .NET 8, avec FFmpeg pour les exports. Le code source n'est (pour l'instant) pas publié dans ce repository. Pour le compiler, il faudra le SDK .NET 8, et Inno Setup 6 pour l'installateur :

```powershell
dotnet test LecteurArcam.sln                                # tests
dotnet build src\LecteurArcam -p:Platform=x64               # application
.\install\Construire-Setup.ps1                              # installateur, dans install\dist
.\docs\assets\source\build.ps1                              # images de cette page
```

</details>

## Crédits / Disclaimer

Les exports utilisent [FFmpeg](https://ffmpeg.org) (version [gyan.dev](https://www.gyan.dev/ffmpeg/builds/), GPLv3). Sa licence est fournie avec l'application.

Bien qu'Arcam Player soit centré sur les clips, l'application convient très bien au visionnage quotidien de vos autres vidéos en `.mp4`, `.m4v` ou `.mov` (films, vidéos YouTube, etc.).

Cette application n'est pas encore complètement finie et est sujette à des modifications au fil du temps. Pensez à toujours vérifier les mises à jour. Il est prévu qu'elle passe open-source lorsque je jugerai le projet complet. Cela dit, je vous remercie de l'utiliser, si vous avez un feedback ou un bug à signaler, contactez-moi sur Discord : anekiw

<sub>Les jeux montrés appartiennent à leurs propriétaires respectifs. Arcam Player n'est ni affilié à eux ni approuvé par eux, pas plus que par AMD, NVIDIA, Medal, Microsoft ou Discord.</sub>
