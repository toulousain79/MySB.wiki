# Description - EN

**This script is not intended to solicit illegal actions! I can not be held responsible for the use that you could doing it! Thank you to reconsider the installation and use of MySB. I developed this tool only for pleasure and passion for my job.**

**You are not allowed to use MySB for resale as a service!!!**

===

## MySB

[![Donate](https://img.shields.io/badge/Paypal-Donate-blue.svg?style=plastic&logo=paypal)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=W23FUB5NNXLR4) [![Donate](https://img.shields.io/badge/BitCoin-Donate-orange.svg?style=plastic&logo=bitcoin)](https://www.blockchain.com/btc/payment_request?address=1HtuGsnSsGoUz7DmRbDLCFnRc41jYEY2FE)

MySB _(My SeedBox)_ is a project to install a secure multi-user SeedBox for a dedicated Debian 10 server _(Buster)_, and could be renamed MySSB, My Secured SeedBox.

All of MySB's interest lies in security through the management of IP blocking lists with PeerGuardian _(or rTorrent)_ for incoming requests, as well as securing DNS queries through DNScrypt-proxy for outgoing requests.

SSL connections are prioritized by rTorrent.

Torrent management is also simplified with NextCloud and the MySB portal for remote data synchronization via Rsync or FTPs, tag management for rTorrent, and filtering of all added .torrent files.

A simple question, do you know who connects to your server ?

### Version

- **Current version** _(stable)_: **v7.1**

**v99.99** is the **development** branch. _DO NOT USE !!!_

### All prerequisites listed below are MANDATORY!

- **Designed** for **dedicated server** only with **Debian Stretch** _(**Ubuntu** is **not supported**)_
- You **must** have a **standard Debian kernel** ! If you can not install a **Debian kernel**, then MySB is **not for you**... _(**PVE kernel** are not **supported**)_
- You must have a **clean dedicated server**.
- You must use an FQDN host name. that is, **myserver.mydomain.ext**.
- Encourage me by **following my project** ;-)

### Features & Services

- **rTorrent** _(Rakshasa) v0.9.7 & v0.9.8 with SSL_
- **libTorrrent** _(Rakshasa) v0.13.7 & v0.13.8_
- **ruTorrent + official plugins**
- **NginX** _(SSL, specific port and some customizations)_
- **PHP7.1-FPM**
- **sFTP** _with Chroot_
- **FTPs** _(FTP over TLS)_
- **Postfix** with _(or without)_ SMTP authentication _(Gmail, Free, Ovh, Yahoo and Zoho)_
- **Seedbox-Manager** _(optionnal)_
- **NetData** _(server analytics and monitoring)_
- **NextCloud** _(optionnal but **recommended**)_
- **OpenVPN** _(optionnal); Multi TUN/TAP configuration, with or without redirection of traffic. Add AES-NI support._
- **CakeBox-Light** _(optionnal)_
- **PlexMedia Server** _(optionnal, requires additional manual configuration)_
- **Tautulli (PlexPy)** _(if Plexmedia is installed)_
- **Shell In A Box**
- **Webmin** _(optionnal)_
- **Samba share** for each users _(VPN access)_
- **NFS share** for each users _(VPN access)_
- **PeerGuardian** for managing blocking lists
- **DNScrypt-proxy** with Bind9 as DNS caching
- **Let's Encrypt** _(obtaining a free signed certificate for MySB portal access)_
- **Fail2ban** _(optionnal but **recommended**)_
- **RKHunter**
- **MySB portal** (_ability to manage trackers, block lists, users, rTorrent and more)_
- **Special features of MySB**
  - Auto retrieve SSL certificates for all trackers _(if certificate is available)_
  - Block all possibilities to use any listed trackers that was not activated in MySB portal
  - BlockList usage _(PeerGuardian)_
  - Monitoring service available for some providers _(OVH, Online, Digicube, Hetzner)_
  - Access restricted by IP for all server access _(can be disabled)_
  - Dynamic IP Management for IP restriction _(DynDNS, No-IP, ...)_
  - Language select _(english or french)_
  - Using scripts after a download is complete _(direct or scheduled synchronization, via FTP or rsync)_
  - Prioritize secure connections via SSL for rTorrent _(depends on trackers)_
  - Automatic creation of several 'Watch' directory _(management via the MySB portal)_
  - Access to 'Watch' folders via FTP, Samba _(OpenVPN)_ or NextCloud _(web interface or client application)_
  - Encrypting outbound DNS queries with DNScrypt-proxy
  - Selecting the type of authorized tracker _(private/semi-private and/or public)_
  - Automatic filtering of all added .torrent to disable annoncers blocked by a blocking list
  - Update system for your Seedbox

### Additional ruTorrent plugins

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

### Validated servers

- OVH _(with a standard kernel)_
- KimSufi (OVH) _(with a standard kernel)_
- SoYouStart (OVH) _(with a standard kernel)_
- Online
- Digicube _(with a standard kernel)_
- Hetzner
- FirstHeberg
- Dedimax

### Bugs

- Please, tell me.

====

## Warnings

### Knowledge of Linux

- **ALL** your usernames and password should be written **without** space.
- **DO NOT** change anything in your server, if you have a doubt ask your question before.
- **DO NOT** try to reconfigure packages using other tutorials or yourself. This could cause problems when you update MySB.
- **TO UPGRADE** your system, please use **MySB_UpgradeSystem** command. _(This command is comparable to apt-get update + apt-get upgrade)_

### OVH servers	_(OVH, KimSufi, SoYouStart)_

- Use the **default distribution kernel**. In your OVH manager interface, when you start the installation process, choose **Custom install**, and **Use of kernel distribution**.

- You can monitor your server, just specify it when installing MySB. **BUT** you must **disable** service in the OVH interface **before** the MySB installation. If you enable monitoring with MySB, the IP addresses of your provider will be **added** to the global whitelist (PeerGuardian, Fail2Ban, IPTables) and those addresses **will not be filtered **.

- If you leave the monitoring enable in the OVH interface **AND** you do not activated it during installation of MySB, your server may be **rebooted in rescue mode** by the OVH staff... If you want use the monitoring, you **must** first disable it **BEFORE** start the MySB installation. You can reactivate it **AFTER** the END of installation. You can also disable the Real Time Monitoring (RTM), read this page. [Real Time Monitoring (RTM)](http://www.torrent-invites.com/showthread.php?t=39022)

====

## Changelog

Take a look at [Changelog.md](https://github.com/toulousain79/MySB/blob/v7.1/Changelog.md), it's all there.

## License

Copyright (c) 2013 toulousain79
--> Licensed under the MIT License: http://choosealicense.com/licenses/mit/

====

## [WiKi](https://github.com/toulousain79/MySB/wiki)

### Installation / Upgrade

- [Installation](https://github.com/toulousain79/MySB/wiki/%5BInstall%5D-Installation)
- [Upgrade](https://github.com/toulousain79/MySB/wiki/%5BInstall%5D-Upgrade)
- [Screenshots](https://github.com/toulousain79/MySB/wiki/%5BInstall%5D-Screenshots)

### Commands and scripts

- [Commands](https://github.com/toulousain79/MySB/wiki/%5BCommands%5D-Commands-&-scripts)

### MySB Portal

- [Screenshots](https://github.com/toulousain79/MySB/wiki/%5BPortal%5D-Screenshots)
- [Users rights](https://github.com/toulousain79/MySB/wiki/%5BPortal%5D-Users-rights)

### Help

- [Blocklists](https://github.com/toulousain79/MySB/wiki/%5BHelp%5D-Blocklists)
- [OpenVPN](https://github.com/toulousain79/MySB/wiki/%5BHelp%5D-OpenVPN)
- [NextCloud](https://github.com/toulousain79/MySB/wiki/%5BHelp%5D-NextCloud)
- [DNScrypt-proxy](https://github.com/toulousain79/MySB/wiki/%5BHelp%5D-Renew-DNScrypt-Resolvers)

### Support

[Support](https://github.com/toulousain79/MySB/wiki/%5BHelp%5D-Support)
