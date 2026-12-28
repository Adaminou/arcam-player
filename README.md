**English** · [Français](README.fr.md)

<p align="center">
  <img src="docs/assets/hero.webp" alt="Arcam Player: the clip gallery, and a clip being trimmed" width="100%">
</p>

<!-- Badges come from img.shields.io. The local preview in Claude Desktop can hide them, GitHub shows them. -->
<p align="center">
  <a href="https://github.com/Adaminou/arcam-player/releases/latest"><img src="https://img.shields.io/github/v/release/Adaminou/arcam-player?style=flat-square&label=release&color=41b8ff&labelColor=16161a" alt="Latest release"></a>
  <a href="https://apps.microsoft.com/detail/9PM9BZPB1SM7"><img src="https://img.shields.io/badge/Microsoft_Store-download-41b8ff?style=flat-square&amp;labelColor=16161a&amp;logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI2ZmZiI%2BPHBhdGggZmlsbC1ydWxlPSJldmVub2RkIiBkPSJNOCA2VjQuNUEyLjUgMi41IDAgMCAxIDEwLjUwMCAyaDNBMi41MDAgMi41MDAgMCAwIDEgMTYgNC41MDBWNmg1djEyLjUwMEEyLjUwMCAyLjUwMCAwIDAgMSAxOC41MDAgMjFoLTEzQTIuNTAwIDIuNTAwIDAgMCAxIDMgMTguNTAwVjZabTEuODAwIDBoNC40MDBWNC41MDBhLjcuNyAwIDAgMC0uNy0uN2gtM2EuNy43IDAgMCAwLS43LjdaTTcuNzAwIDkuMjAwdjMuOTAwaDMuOTAwVjkuMjAwWm00LjcwMCAwdjMuOTAwaDMuOTAwVjkuMjAwWm0tNC43MDAgNC43MDB2My45MDBoMy45MDB2LTMuOTAwWm00LjcwMCAwdjMuOTAwaDMuOTAwdi0zLjkwMFoiLz48L3N2Zz4%3D" alt="Get it from the Microsoft Store"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-41b8ff?style=flat-square&labelColor=16161a" alt="Windows 10 and 11">
  <a href="https://www.virustotal.com/gui/file/2decdf5fc95b18b4ef364799488ee72812fe08ea55634bf665ca999711f9b6d3"><img src="https://img.shields.io/badge/VirusTotal-report-41b8ff?style=flat-square&labelColor=16161a&logo=virustotal&logoColor=white" alt="VirusTotal report"></a>
</p>

<p align="center">
  <b><a href="https://github.com/Adaminou/arcam-player/releases/latest">Download for Windows</a></b>
  &nbsp;·&nbsp; <a href="#install">Install</a>
  &nbsp;·&nbsp; <a href="#security">Security</a>
  &nbsp;·&nbsp; <a href="#shortcuts">Shortcuts</a>
</p>

Arcam Player opens the clips recorded by Radeon ReLive, Medal, ShadowPlay or Xbox Game Bar (or any other clip recording software). It shows them in one gallery, grouped by game, and lets you easily edit or export a clip without a separate video editor. For now, the app is only available in English and French.

## Features

<p align="center">
  <img src="docs/assets/gallery.webp" alt="Clip gallery: ReLive, Medal, ShadowPlay and Game Bar, grouped by game" width="49%">
  <img src="docs/assets/edit.webp" alt="Edit a clip: trim, crop, rotate, add a fade or adjust the sound" width="49%">
</p>
<p align="center">
  <img src="docs/assets/export.webp" alt="Export for Discord: compressed MP4 (under 10 MB) or GIF, or copy to the clipboard" width="49%">
  <img src="docs/assets/cleanup.webp" alt="Clean up: free up space by sorting by size, duplicates, unreadable files, etc" width="49%">
</p>
<p align="center">
  <img src="docs/assets/pen.webp" alt="Pen: point out key areas while your clips play" width="49%">
  <img src="docs/assets/themes.webp" alt="Themes: System, Dark or the dedicated Arcam theme, with different accent colors" width="49%">
</p>

An edited clip is exported as a new file and the original stays intact

**Also in the player**

- Playback speed from 0.25x to 2x
- Built-in zoom
- PiP mode
- Volume booster
- Albums and sorting system

… as well as other options

## Install

1. Download `ArcamPlayer-Setup-x.y.z.exe` from the [latest release](https://github.com/Adaminou/arcam-player/releases/latest).
2. Run it. It installs for your Windows account only, so it doesn't need administrator rights.
3. Windows may show "Windows protected your PC", because the app is not code-signed (for now). Select **More info**, then **Run anyway**. (To check that the file is safe, see [Security](#security))

Arcam Player needs 64-bit Windows 10 (version 2004) or later, and opens `.mp4`, `.m4v` and `.mov` files. To update, run the new Setup over the old version. Your settings are kept.

## Security

The installer is not code-signed, so Windows can't tell you who made it. You can compare your download with these values:

| File | SHA-256 | VirusTotal | Microsoft Defender |
|---|---|---|---|
| `ArcamPlayer-Setup-1.0.12.exe` (installer) | `2decdf5fc95b18b4ef364799488ee72812fe08ea55634bf665ca999711f9b6d3` | [Report](https://www.virustotal.com/gui/file/2decdf5fc95b18b4ef364799488ee72812fe08ea55634bf665ca999711f9b6d3) | No threats found on 28 December 2026 |
| `ArcamPlayer.exe` (installed app) | `778df590a27bb7d88c8329cfc83f894b73b48af4fb04ca72b8d9bad95e1311b4` | [Report](https://www.virustotal.com/gui/file/778df590a27bb7d88c8329cfc83f894b73b48af4fb04ca72b8d9bad95e1311b4) | No threats found on 28 December 2026 |

In PowerShell, from the folder that contains the download:

```powershell
Get-FileHash .\ArcamPlayer-Setup-1.0.12.exe -Algorithm SHA256
```

<details>
<summary>Microsoft Defender scan</summary>

<br>

<img src="docs/assets/defender-scan.png" alt="Microsoft Defender scan of the installer" width="100%">

The 1.0.12 installer and app were scanned with definitions 1.467.208.0. To scan your own copy, right-click the file and select **Scan with Microsoft Defender**.

</details>

Arcam Player runs locally, so it collects no data. Your clips are never published online, and the app never checks for updates automatically: it contacts GitHub only when you click "Check" in Settings. If Windows is missing the extension a clip needs, the app can open its page in the Microsoft Store. You can uninstall it from Windows Settings.

## Shortcuts

<details>
<summary>Keyboard shortcuts</summary>

<br>

| Key | Action | Key | Action |
|---|---|---|---|
| `Space` / `K` | Play / pause | `F` | Favorite |
| `←` `→` | 5 s back / forward | `Delete` | Move to Recycle Bin |
| `J` `L` | 10 s back / forward | `Ctrl+Z` | Restore the clip |
| `,` `.` | Previous / next frame | `Ctrl+C` | Copy |
| `I` `O` | Trim start / end | `S` | Take snapshot |
| `↑` `↓` | Volume | `D` | Pen |
| `M` | Mute | `P` | Mini player (PiP) |
| `F11` | Full screen | `R` | Rotate |

Most of them can be changed in **Settings > Shortcuts**.

</details>

## Development

<details>
<summary>Stack and build commands</summary>

<br>

C# and WinUI 3 on .NET 8, with FFmpeg for exports. The source code is not published in this repository (for now). Building it will require the .NET 8 SDK, and Inno Setup 6 for the installer:

```powershell
dotnet test LecteurArcam.sln                                # tests
dotnet build src\LecteurArcam -p:Platform=x64               # app
.\install\Construire-Setup.ps1                              # installer, in install\dist
.\docs\assets\source\build.ps1                              # images of this page
```

</details>

## Credits / Disclaimer

Exports use [FFmpeg](https://ffmpeg.org) ([gyan.dev](https://www.gyan.dev/ffmpeg/builds/) build, GPLv3). Its license ships with the app.

Although Arcam Player is focused on clips, it also works very well for everyday viewing of your other `.mp4`, `.m4v` or `.mov` videos (movies, YouTube videos, etc.).

This app is not completely finished yet and will keep changing over time, so remember to check for updates. I plan to make it open source once I consider the project complete. That said, thank you for using it! If you have feedback or a bug to report, contact me on Discord: anekiw

<sub>The games shown belong to their respective owners. Arcam Player is not affiliated with or endorsed by them, or by AMD, NVIDIA, Medal, Microsoft or Discord.</sub>
