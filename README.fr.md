<div align="center">

# Téléchargements

Les apps d'Étagère, prêtes à installer.

[**Toutes les versions →**](https://github.com/etagere-apps/downloads/releases)

[English](README.md) · **Français**

</div>

Ce dépôt ne contient pas de code : il sert uniquement à distribuer les apps. Chaque version est une
[release](https://github.com/etagere-apps/downloads/releases) nommée `<app>-v<version>`, avec l'app dans une image
disque chiffrée en AES-256 : tout le monde peut la télécharger, mais elle ne s'ouvre qu'avec le mot de passe des
téléchargements.

## Les apps

| App | Description | Plateforme | Versions |
| --- | --- | --- | --- |
| **Portail** | Un serveur VPN WireGuard pour le Mac qui reste à la maison : de n'importe où, un iPhone, un iPad ou un autre Mac rejoint le réseau de la maison. | macOS 14 ou ultérieur | [`portail-v*`](https://github.com/etagere-apps/downloads/releases?q=portail-v&expanded=true) |

## Installer

1. Télécharge le `.dmg` de la dernière version de l'app, dans la section **Assets**.
2. Ouvre-le et saisis le mot de passe des téléchargements : demande-le si tu ne l'as pas.
3. Glisse l'app sur le lien **Applications** de la fenêtre, puis ouvre-la depuis Applications.

Les apps sont signées avec un certificat Developer ID et notarisées par Apple : elles s'ouvrent sans
avertissement de Gatekeeper.

## Publication

Les releases sont publiées par le `make release` de chaque app, qui chiffre l'app notarisée dans son image disque.
Le code des apps reste dans leurs dépôts privés.
