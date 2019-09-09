# Description - FR

**Ce script ne vise pas à solliciter des actions illégales! Je ne peux pas être tenu pour responsable de l'utilisation que vous pourriez en faire! Merci de reconsidérer l'installation et l'utilisation de MySB. J'ai développé cet outil uniquement pour le plaisir et la passion pour mon travail.**

**Vous n'êtes pas autorisé à utiliser MySB pour la revente en tant que service!!!**

====

## MySB

[![Faire un don](https://img.shields.io/badge/Paypal-Faire%20un%20don-blue.svg?style=plastic&logo=paypal)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=26PKHX8PGHLWG) [![Faire un don](https://img.shields.io/badge/BitCoin-Faire%20un%20don-orange.svg?style=plastic&logo=bitcoin)](https://www.blockchain.com/btc/payment_request?address=1HtuGsnSsGoUz7DmRbDLCFnRc41jYEY2FE)

MySB _(My SeedBox)_ est un projet permettant l'installation d'une SeedBox sécurisée multi-utilisateurs pour un serveur dédié sous Debian 9 _(Stretch)_, et pourrait être renommé MySSB, My Secured SeedBox.

Tout l'intérêt de MySB réside dans la sécurité via la gestion de listes de blocage d'IP avec PeerGuardian _(ou rTorrent)_ pour les requêtes entrantes, ainsi que la sécurisation des requêtes DNS grâce à DNScrypt-proxy pour les requêtes sortantes.

Les connections SSL sont priorisées par rTorrent.

La gestion des torrents est également simplifiée grâce à NextCloud et au portail MySB pour la synchronisation distante des données par Rsync ou FTPs, ainsi que par la gestion des labels pour rTorrent.

Une question simple, savez-vous qui se connecte à votre serveur ?

### Version

- **Version actuelle** _(stable)_: **v7.0**

La version **v99.99** est la branche de **développement**. _NE PAS UTILISER !!!_

### Toutes les conditions préalables énumérées ci-dessous sont OBLIGATOIRES

- **Conçu** pour **serveur dédié** uniquement avec **Debian Stretch** _(Ubuntu **N**'est **PAS** pris en charge)_
- Vous **devez** avoir un **noyau Debian standard**! Si vous ne pouvez pas installer un noyau **standard**, MySB **N**'est **PAS** pour vous... _(les **noyaux PVE** **ne** sont **pas** pris en charge)_
- Vous devez avoir un serveur dédié **vierge** de toute installation.
- Vous devez utiliser un nom d'hôte FQDN. c'est à dire sous la forme **monserveur.mondomaine.ext**.
- Encouragez-moi en **suivant** mon projet ;-)

### Caractéristiques et services

- **rTorrent** _(Rakshasa) v0.9.6 & v0.9.7 avec SSL_
- **libTorrrent** _(Rakshasa) v0.13.6 & v0.13.7_
- **ruTorrent + plugins officiels**
- **NginX** _(SSL, port spécifique et certaines personnalisations)_
- **PHP7.1-FPM**
- **sFTP** _avec Chroot_
- **FTPs** _(FTP via TLS)_
- **Postfix** avec _(ou sans)_ authentication SMTP _(Gmail, Free, Ovh, Yahoo et Zoho)_
- **Seedbox-Manager** _(optionnel)_
- **NetData** _(analyse et surveillance du serveur)_
- **NextCloud** _(optionnel mais **recommandé**)_
- **OpenVPN** _(optionnel); multi configuration TUN/TAP, avec ou sans redirection du traffic. Support de AES-NI._
- **CakeBox-Light** _(optionnel)_
- **PlexMedia Server** _(optionnel, nécessite une configuration manuelle supplémentaire)_
- **Tautulli (PlexPy)** _(si Plexmedia est installé)_
- **Shell In A Box**
- **Webmin** _(optionnel)_
- **Partage Samba** pour chaque utilisateur _(via l'accès VPN)_
- **Partage NFS** pour chaque utilisateur _(via l'accès VPN)_
- **PeerGuardian** pour la gestion des listes de blocage
- **DNScrypt-proxy** avec Bind9 en tant que cache DNS
- **Let's Encrypt** _(obtention d'un certificat signé gratuit pour l'accès au portail MySB et de tous les services Web)_
- **Fail2ban** _(optionnel mais **recommandé**)_
- **RKHunter**
- **Portail MySB** (_possibilité de gérer les trackers, les listes de blocages, les utilisateurs, rTorrent et plus encore)_
- **Fonctions spéciales de MySB**
  - Récupération automatique des certificats SSL pour tous les trakers _(si un certificat est disponible)_
  - Bloquer toutes les possibilités d'utiliser les trackers listés qui n'ont pas été activés dans le portail MySB
  - Utilisation de listes de blocage _(PeerGuardian)_
  - Service de surveillance disponible pour certains hébergeurs _(OVH, Online, Digicube et Hetzner)_
  - Accès restreint par IP pour tout accès au serveur _(peut être désactivé)_
  - Gestion de vos IP dynamiques pour la restriction par IP _(DynDNS, No-IP, ...)_
  - Sélection de la langue _(anglais ou français)_
  - Utilisation de scripts après un téléchargement terminé _(Synchronisation directe ou programmée, via FTPs ou rsync)_
  - Prioriser les connexions sécurisées via SSL pour rTorrent _(dépend des trackers)_
  - Création automatique de plusieurs dossiers 'Watch' pour rTorrent _(Gestion via le portail MySB)_
  - Accès aux dossiers 'Watch' via FTPs, sFTP, Samba _(via OpenVPN)_ ou NextCloud _(interface web ou application cliente)_
  - Chiffrement des requêtes DNS sortantes grâce à DNScrypt-proxy
  - Sélection du type de tracker autorisé _(privés/semi-privés et/ou publique)_
  - Filtrage automatique de tous les .torrent ajouté pour désactiver les annonceurs bloqués par une liste de blocage
  - Système de mise à jour de votre Seedbox

### Autres plugins ruTorrent

- Mobile
- Pause WebUI
- Chat
- Logoff
- tAdd-Labels
- Filemanager
- Mediastream
- Fileshare
- NFO
- RatioColor
- FileUpload
- Stream
- Favicons trackers
- Themes Oblivion, Material Design, club-QuickBox
- ...

### Serveurs validés

- OVH _(avec un kernel standard)_
- KimSufi (OVH) _(avec un kernel standard)_
- SoYouStart (OVH) _(avec un kernel standard)_
- Online
- Digicube _(avec un kernel standard)_
- Hetzner
- FirstHeberg
- Dedimax

### Bugs

- Prévenez-moi...

====

## Avertissements

### Connaissance de Linux

- **TOUS** vos noms d'utilisateur et votre mot de passe doivent être écrits **sans** espace.
- **NE PAS** modifier n'importe quoi dans votre serveur, si vous avez un doute posez votre question avant.
- **NE PAS** essayer de reconfigurer les paquets en utilisant d'autres tutoriels ou vous-même. Cela pourrait poser des problèmes quand vous mettrez à jour MySB. Ou même générer un dysfonctionnement de MySB.
- **POUR METTRE A JOUR** votre système, utilisez la commande **MySB_UpgradeSystem**. _(Cette commande est comparable à apt-get update + apt-get upgrade)_

### Serveurs OVH _(OVH, KimSufi, SoYouStart)_

- Utilisez le noyau de distribution **par défaut**. Dans votre interface de gestion OVH, lorsque vous démarrez le processus d'installation, choisissez **Installation personnalisée** et **Utilisation du noyau de la distribution**.

- Vous pouvez monitorer votre serveur. Il faut simplement le spécifier lors de l'installation de MySB. **MAIS** il faut **désactiver** ce service dans l'interface OVH **avant** l'installation de MySB. Si vous autorisez la surveillance avec MySB, les adresses IP de votre fournisseur seront **ajoutées** à la liste blanche globale (PeerGuardian, Fail2Ban, IPTables) et ces adresses **ne seront pas filtrées**.

- Si vous laissez active la surveillance de votre serveur dans l'interface OVH **ET** que vous ne l'avez pas activé pendant l'installation de MySB, votre serveur pourra être **redémarré en mode de secours** par le personnel OVH... Si vous souhaitez utiliser le service de monitoring , alors vous **devez** d'abord le désactiver **AVANT** de démarrer l'installation de MySB. Vous pourrez le réactiver **APRÈS** la FIN de l'installation. Vous pouvez également désactiver le Real Time Monitoring (RTM), lire cette page. [Real Time Monitoring (RTM)](http://www.torrent-invites.com/showthread.php?t=39022)

====

## Changelog

Jeter un coup d'œil à [Changelog.md](https://github.com/toulousain79/MySB/blob/v7.0/Changelog.md), tout est là.

## License

Copyright (c) 2013 toulousain79
--> Licence sous licence MIT: <http://choosealicense.com/licenses/mit/>

====

## [WiKi](https://github.com/toulousain79/MySB/wiki)

### Installation / Mise à jour

- [Installation](https://github.com/toulousain79/MySB/wiki/%5BInstall%5D-Installation)
- [Mise à jour](https://github.com/toulousain79/MySB/wiki/%5BInstall%5D-Upgrade)
- [Captures d'écran](https://github.com/toulousain79/MySB/wiki/%5BInstall%5D-Screenshots)

### Commandes et scripts

- [Commandes](https://github.com/toulousain79/MySB/wiki/%5BCommands%5D-Commands-&-scripts)

### Portail MySB

- [Captures d'écran](https://github.com/toulousain79/MySB/wiki/%5BPortal%5D-Screenshots)
- [Droits des utilisateurs](https://github.com/toulousain79/MySB/wiki/%5BPortal%5D-Users-rights)

### Aide

- [Liste de blocage](https://github.com/toulousain79/MySB/wiki/%5BHelp%5D-Blocklists)
- [OpenVPN](https://github.com/toulousain79/MySB/wiki/%5BHelp%5D-OpenVPN)
- [NextCloud](https://github.com/toulousain79/MySB/wiki/%5BHelp%5D-NextCloud)
- [DNScrypt-proxy](https://github.com/toulousain79/MySB/wiki/%5BHelp%5D-Renew-DNScrypt-Resolvers)

### Support

[Support](https://github.com/toulousain79/MySB/wiki/%5BHelp%5D-Support)
