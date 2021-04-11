# "Host" VM
```bash
apt install nbd-server

tee /etc/nbd-server/conf.d/win10_2.conf << END
[win10_2]
    exportname = /data/vm/pool0/win10_2.raw
    port = 10809
    readonly = false
END
```

`/etc/nbd-server/config`:
```
user = ajr
group = ajr
```

```bash
ufw allow from 10.90.1.1 to 10.90.1.10 port 10809 proto tcp

systemctl restart nbd-server
```


# VM XML
```bash
<disk type='network' device='disk'>
    <driver name="qemu" type="raw"/>
    <source protocol="nbd" name='win10_2'>
        <host name="10.90.1.10" port="10809"/>
    </source>
    <target dev="vdc" bus="sata" />
</disk>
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