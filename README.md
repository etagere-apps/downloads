<div align="center">

# Downloads

Étagère's apps, ready to install.

[**All releases →**](https://github.com/etagere-apps/downloads/releases)

**English** · [Français](README.fr.md)

</div>

This repository holds no code: it only distributes the apps. Each version is a
[release](https://github.com/etagere-apps/downloads/releases) tagged `<app>-v<version>`, with the app in a disk
image encrypted with AES-256: anyone can download it, but it only opens with the downloads password.

## Apps

| App | Description | Platform | Releases |
| --- | --- | --- | --- |
| **Portail** | A WireGuard VPN server for the Mac that stays at home: from anywhere, an iPhone, an iPad or another Mac joins the home network. | macOS 14 or later | [`portail-v*`](https://github.com/etagere-apps/downloads/releases?q=portail-v&expanded=true) |

## Install

1. Download the `.dmg` of the app's latest release, under **Assets**.
2. Open it and enter the downloads password: ask for it if you don't have it.
3. Drag the app onto the **Applications** link in the window, then open it from Applications.

The apps are signed with a Developer ID certificate and notarized by Apple: they open without a Gatekeeper
warning.

## Publishing

Releases are published by each app's `make release`, which encrypts the notarized app into its disk image. The
apps' code stays in their private repositories.
