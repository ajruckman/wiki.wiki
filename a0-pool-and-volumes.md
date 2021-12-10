```bash
zpool create -O atime=off -O relatime=off -o ashift=12 a0 mirror \
    /dev/disk/by-id/wwn-0x5000c500dc989883 \
    /dev/disk/by-id/wwn-0x5000c500dca32ea4 \
    /dev/disk/by-id/wwn-0x5000c500dca53f54

zfs allow ajr create,mount a0
```

As `ajr`:
```bash
zfs create a0/r
zfs create a0/v

zfs create a0/r/code
zfs create a0/r/data
zfs create a0/r/datac
zfs create a0/r/edu
zfs create a0/r/media
zfs create a0/r/photo
zfs create a0/r/vault
zfs create a0/r/work

zfs create a0/v/bin
zfs create a0/v/data
zfs create a0/v/datac
zfs create a0/v/game
```

As root:
```bash
zfs set sync=disabled a0/v

zfs set compression=lz4 a0/r/datac
zfs set compression=lz4 a0/v/datac

zfs list -H -o name | grep / | xargs -n1 zfs mount
```

```bash
sudo iostat --human -x 1
```

Bay A: `wwn-0x5000c500dc989883`  
Bay B: `wwn-0x5000c500dca32ea4`  
Bay C: `wwn-0x5000c500dca53f54`  