<div align="center">

# Téléchargements

Les apps d'Étagère, prêtes à installer.

[**Toutes les versions →**](https://github.com/etagere-apps/downloads/releases)

</div>

Ce dépôt ne contient pas de code : il sert uniquement à distribuer les apps. Chaque version est une
[release](https://github.com/etagere-apps/downloads/releases) avec son zip, nommée `<app>-v<version>`.

## Les apps

| App | Description | Plateforme | Versions |
| --- | --- | --- | --- |
| **Portail** | Un serveur VPN WireGuard pour le Mac qui reste à la maison : depuis l'extérieur, l'iPhone, l'iPad ou un autre Mac rejoignent le réseau de la maison. | macOS 14 ou ultérieur | [`portail-v*`](https://github.com/etagere-apps/downloads/releases?q=portail-v&expanded=true) |

## Installer

1. Télécharge le zip de la dernière version de l'app, dans la section **Assets** de sa release.
2. Ouvre-le : l'app apparaît à côté.
3. Glisse-la dans le dossier **Applications**, puis ouvre-la.

Les apps sont signées avec un certificat Developer ID et notarisées par Apple : elles s'ouvrent sans avertissement
de Gatekeeper.

## Publication

Les releases sont publiées automatiquement par le `make release` de chaque app, avec son zip notarisé. Le code des
apps reste dans leurs dépôts privés.
