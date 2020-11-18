# Upgrade

## How to upgrade from previous version

Use this command on your terminal.

```bash
MySB_UpgradeMe
```

![Upgrade v2.1 to v3.0](img/Upgrade_v2.1_to_v3.0_0.jpg)

![Upgrade v2.1 to v3.0](img/Upgrade_v2.1_to_v3.0_1.jpg)

## Some problems

Please, execute the next comands:

```bash
source /opt/MySB/inc/vars
gfnManageDirAndFiles 'global'
MySB_GitHubRepoUpdate
```

Wait for 30 seconds and now you can execute the upgrade:

```bash
MySB_UpgradeMe
```
