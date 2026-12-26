<div align="center">

# Downloads

Étagère's apps, ready to install.

[**All releases →**](https://github.com/etagere-apps/downloads/releases)

</div>

This repository holds no code: it only distributes the apps. Each version is a
[release](https://github.com/etagere-apps/downloads/releases) with its zip, tagged `<app>-v<version>`.

## Apps

| App | Description | Platform | Releases |
| --- | --- | --- | --- |
| **Portail** | A WireGuard VPN server for the Mac that stays at home: from anywhere, an iPhone, an iPad or another Mac joins the home network. | macOS 14 or later | [`portail-v*`](https://github.com/etagere-apps/downloads/releases?q=portail-v&expanded=true) |

## Install

1. Download the zip of the app's latest release, under **Assets**.
2. Open it: the app appears next to it.
3. Drag it into the **Applications** folder, then open it.

The apps are signed with a Developer ID certificate and notarized by Apple: they open without a Gatekeeper
warning.

## Publishing

Releases are published by each app's `make release`, with its notarized zip. The apps' code stays in their
private repositories.
