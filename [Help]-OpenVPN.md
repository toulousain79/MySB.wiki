# OpenVPN

To use your VPN you will need a VPN client compatible with [OpenVPN](http://openvpn.net/index.php?option=com_content&id=357).
Necessary files to configure your connection are available here:

```bash
http://<Server_Name>:<HTTPs_Port>/?user/openvpn-config-file.html
```

## NFS over OpenVPN

For NFS, you can mount the '/home/username' like below. The IP address can be different depending on the OpenVPN configuration that you have selected.

### NFS v3

```bash
mount -t nfs 10.0.x.1:/home/<user> <mount_dir> -o nolock
```

### NFS v4

```bash
mount -t nfs4 10.0.x.1:/home/<user> <mount_dir> -o nolock
```

## Samba over OpenVPN

For Samba, you can mount the `/home/<user>` like that. The IP address can be different depending on the OpenVPN configuration that you have selected.

```bash
mount -t cifs //10.0.x.1/<user> <mount_dir> -o noatime,nodiratime,username=<user>,password=<password>
```
