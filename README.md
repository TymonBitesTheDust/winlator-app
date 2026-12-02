<!-- fork-header -->
# ExeCute

ExeCute is an Android app that runs Windows `.exe` programs on your phone, fully offline.
It is a rebranded build of [Winlator](https://github.com/brunodev85/winlator) by brunodev85,
which uses Wine and Box64. All credit for the emulation goes to Winlator and the projects listed below.

## Download

Get the latest **ExeCute.apk** from the [Releases page](https://github.com/TymonBitesTheDust/winlator-app/releases/latest),
open it on your phone and allow installing from this source.

## How it is built

Every push to `main` runs [`.github/workflows/build-apk.yml`](.github/workflows/build-apk.yml) on GitHub Actions,
which compiles the APK, signs it and publishes a new Release.
The signing key in `signing/release.p12` is encrypted (AES-256); only the `KEYSTORE_PASSWORD`
Actions secret can unlock it, so every build carries the same signature and installs as an update.

## Changes from upstream

- App name and launcher icon
- Stable signing key, so new builds install as updates
- GitHub Actions build and release workflow

Licensed under the GNU LGPL v2.1, same as upstream (see [LICENSE](LICENSE)).

---

<p align="center">
	<img src="logo.png" width="376" height="128" alt="Winlator Logo" />
</p>

# Winlator

Winlator is an Android application that lets you to run Windows (x86_64) applications with Wine and Box86/Box64.<br>
This repository stores the latest updates for the Winlator app source.<br>
For more information and releases, please visit the main repository: https://github.com/brunodev85/winlator

# Credits and Third-party apps

- GLIBC Patches by [Termux Pacman](https://github.com/termux-pacman/glibc-packages)
- Wine ([winehq.org](https://www.winehq.org/))
- Box86/Box64 by [ptitseb](https://github.com/ptitSeb)
- Mesa (Turnip/Zink/VirGL) ([mesa3d.org](https://www.mesa3d.org))
- DXVK ([github.com/doitsujin/dxvk](https://github.com/doitsujin/dxvk))
- VKD3D ([gitlab.winehq.org/wine/vkd3d](https://gitlab.winehq.org/wine/vkd3d))
- CNC DDraw ([github.com/FunkyFr3sh/cnc-ddraw](https://github.com/FunkyFr3sh/cnc-ddraw))

Special thanks to all the developers involved in these projects.<br>
Thank you to all the people who believe in this project.