# DNScrypt-proxy

If you use DNScrypt and you have problems connecting to or from your server (updating your dynamic IPs, external requests, access to ruTorrent, ...), then it is necessary to update the name resolution servers for DNScrypt-proxy.

Log on to SSH and run the following commands:

```bash
service dnscrypt-proxy full-update
```

To clean Bind cache, just restart BIND service.

BIND will be restarted too every DNScrypt-proxy restarts.

```bash
service bind9 restart
```
