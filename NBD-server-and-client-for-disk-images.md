# VM
```bash
apt install nfs-kernel-server

tee -a /etc/exports << END
/data/vm 10.90.1.1(rw,sync,no_subtree_check,all_squash,anonuid=1000,anongid=1000)
END

systemctl restart nfs-kernel-server

ufw allow from 10.90.1.1 to 10.90.1.10 port nfs
```


# Host
```bash
mkdir /opt/vm/remote
chown v:v /opt/vm/remote


```


















```bash
ufw allow from 10.90.1.1 port 10809 to any port 10809 proto tcp

modprobe nbd

qemu-nbd -c /dev/nbd0 -f qcow2 /data/vm/pool0/win10_2.qcow2

qemu-nbd -d /dev/nbd0
```

```
modprobe nbd

nbd-client 10.90.1.10 10809 /dev/nbd0 -persist
```