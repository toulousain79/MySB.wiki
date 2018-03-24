## OpenVPN

To use your VPN you will need a VPN client compatible with [OpenVPN](http://openvpn.net/index.php?option=com_content&id=357).
Necessary files to configure your connection are available here:
```
http://<Server_Name>:<HTTPs_Port>/?user/openvpn-config-file.html
```
##### NFS and Samba share with OpenVPN
For NFS, you can mount the '/home/username/rtorrent' like below. The IP address can be different depending on the OpenVPN configuration that you have selected.
```
mount -t nfs 10.0.x.1:/home/<User>/rtorrent <mount_dir> -o vers=3,nolock
```
For Samba, you can mount the '/home/<User>' like that. The IP address can be different depending on the OpenVPN configuration that you have selected.
```
mount - <mount_dir> -t cifs -o noatime,nodiratime,UNC=//10.0.x.1/<User>,username=<User>,password=<Password>
```