<div align="center">

<img src="https://raw.githubusercontent.com/ModuMD/.github/main/profile/assets/logo-96.png" width="72" alt="Modu logo">

# Modu 默讀

**Silent as you read, undisturbed as you write.**<br>
The minimal Markdown viewer &amp; editor. Double-click and it's open, as fast as Notepad.

[**⬇ Download the latest version (Windows, ~10 MB)**](https://github.com/ModuMD/modu-release/releases/latest/download/Modu_x64-setup.exe)
&nbsp;·&nbsp;
[All releases](https://github.com/ModuMD/modu-release/releases)
&nbsp;·&nbsp;
[Website](https://modumd.github.io/en/)
&nbsp;·&nbsp;
[**中文**](README.md)

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ModuMD/.github/main/profile/assets/shot-en-dark.webp">
  <img src="https://raw.githubusercontent.com/ModuMD/.github/main/profile/assets/shot-en-light.webp" width="760" alt="Modu main window: file tree on the left, rendered Markdown on the right">
</picture>

</div>

This repository hosts Modu's installers and its issue tracker. For a tour of the features, see the [website](https://modumd.github.io/en/).

## Which file to download

Each release on the [Releases](https://github.com/ModuMD/modu-release/releases) page has these files:

| File | What it is |
|---|---|
| `Modu_x.y.z_x64-setup.exe` | **The installer (recommended).** No administrator rights needed; Modu then keeps itself up to date |
| `Modu_x64-setup.exe` | The same installer under a name that never changes, for direct links |
| `modu.exe` | Portable version: download and run. It does not update itself or register `.md` files |
| `*.sig`, `latest.json` | Used by automatic updates; you don't need them |

## Requirements

- Windows 10 or 11 (64-bit)
- Microsoft Edge WebView2: built into Windows 11 and already present on most Windows 10 PCs. If it is missing, the installer downloads it; for the portable version, install WebView2 first.

A macOS version is in development.

## Installing

1. Download and run the installer, then pick a language (8 are available).
2. The installer is not code-signed yet, so Windows may say "Windows protected your PC". Click **More info** → **Run anyway**.
3. Once installed, `.md` and `.markdown` files open in Modu. If another app still opens them, right-click a file → **Open with** → **Choose another app**, pick Modu and tick **Always use this app**.

## Automatic updates

Modu installed with the installer keeps itself up to date:

- It checks at most once a day, downloads a new version in the background and verifies its signature.
- The update is installed after you close every Modu window, so it never interrupts what you are reading or writing.
- To update right away, or to turn automatic updates off, go to **Settings → About**: there you can **Check for updates**, **Install now**, or switch automatic updates off.

The portable `modu.exe` only tells you a new version is out; download it yourself.

## Uninstalling

In Windows **Settings → Apps → Installed apps**, find Modu → **Uninstall**.

Settings are kept in `%APPDATA%\app.modu.desktop\`. To remove them too, delete that folder after uninstalling.

## Privacy

Modu needs no account, and your documents stay on your computer. It goes online only to:

- check GitHub for a new version, once a day
- show web images in your documents

## Issues and suggestions

Report problems in [Issues](https://github.com/ModuMD/modu-release/issues); please search first in case it has already been reported. Include:

- your Modu version (**Settings → About**) and Windows version
- the steps, what you expected, and what happened instead
- if it involves a particular document, a `.md` file or screenshot that shows the problem

Feature suggestions are welcome as issues too.

## Release notes

Changes in each version are listed on the [Releases](https://github.com/ModuMD/modu-release/releases) page.

<sub>Modu is free to download and use.</sub>
