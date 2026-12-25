# HopTS

*[English](README.md) · Français*

Client de sessions distantes léger pour Windows, macOS, Debian/Ubuntu et Android : SSH, RDP, VNC, Telnet, transfert de fichiers et consoles web dans une seule fenêtre, avec vos identifiants dans un document entièrement chiffré. Tout est intégré, il n'y a aucun autre client à installer. HopTS est actuellement gratuit.

![Une session SSH dans HopTS, avec l'arbre des connexions à gauche](images/ssh.webp)

## Télécharger

**[Télécharger HopTS sur techsys.ch](https://www.techsys.ch/fr/hopts/#download)**

| Système | Fichier |
| --- | --- |
| Windows 10 et 11 (x64) | `HopTS_x.y.z_x64-setup.exe` (ou `.msi`) |
| macOS (Apple Silicon et Intel) | `HopTS_x.y.z_universal.dmg` |
| Debian 12 et plus récent, Ubuntu 22.04 et plus récent (x64) | `HopTS_x.y.z_amd64.deb` |
| Android (téléphones et tablettes ARM 64 bits) | `HopTS_x.y.z_android-arm64.apk` |

**Windows.** L'installateur n'est pas signé : Windows affiche « Windows a protégé votre ordinateur ». Cliquer sur *Informations complémentaires*, puis *Exécuter quand même*.

**macOS.** Ouvrir le `.dmg` et glisser HopTS dans *Applications*. L'appli n'est pas notariée par Apple, donc macOS la bloque la première fois : ouvrir *Réglages Système > Confidentialité et sécurité* et cliquer sur *Ouvrir quand même*. Accepter l'autorisation *Réseau local* quand macOS la demande.

**Debian/Ubuntu.** Installer le paquet avec `apt`, qui télécharge aussi les dépendances :

```sh
sudo apt install ./HopTS_x.y.z_amd64.deb
```

**Android.** Ouvrir le `.apk` sur le téléphone et autoriser l'installation depuis cette appli quand Android le demande. Les versions suivantes s'installent par-dessus.

## Fonctions principales

- Sessions SSH, RDP, VNC et Telnet en onglets, rangées dans un arbre de dossiers
- Tunnels SSH, et explorateur de fichiers en SFTP ou SCP
- Consoles web (Proxmox, pare-feu, NAS…) dans un onglet, page de connexion remplie
- Copier-coller dans les deux sens entre l'ordinateur et les sessions
- Identifiants partagés entre connexions, dans un document chiffré avec Argon2id et XChaCha20-Poly1305
- Interface en français, anglais, allemand et chinois, thèmes clair et sombre

La liste complète est dans [FEATURES.fr.md](FEATURES.fr.md).

![Un serveur Windows ouvert en RDP dans HopTS](images/rdp.webp)

## Mises à jour

HopTS se met à jour tout seul : **Aide > Mises à jour** télécharge la dernière version publiée ici et l'installe. HopTS vérifie aussi une fois par jour au démarrage, ce qui se désactive dans *Fichier > Options > Mises à jour*. Il demande seulement à GitHub quelle est la dernière version : HopTS n'a aucune télémétrie.

Chaque version ouvre des sessions pendant une durée limitée, affichée dans *Aide > À propos*, et HopTS prévient 30 jours avant. La mise à jour est gratuite et repousse cette date. Ensuite, les documents s'ouvrent toujours et les mots de passe peuvent toujours être copiés et exportés.

## Licence

HopTS est un logiciel propriétaire, actuellement gratuit : voir [LICENSE](LICENSE). Les bibliothèques utilisées et leurs licences sont dans [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). Ce dépôt contient les versions publiées et leur documentation, pas le code source.

© 2026 [techsys.ch](https://www.techsys.ch/fr/hopts/)
