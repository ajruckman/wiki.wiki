### `recordsize` investigation 

- `audio`: `256k`
- `bin`: `16K`
- `code`: `8K`
- `data`: `128K`
- `datac`: `128K`
- `edu`: `32k`
- `game`: `16K`
- `photo`: `512K`
- `vault`: `32k`
- `video`: `1M`
- `work`: `32k`
- `kvm`: `64k` - default qcow2 cluster size
-----

### ZFS

```bash
tee /etc/modprobe.d/zfs.conf << END
options zfs zfs_arc_min=0
options zfs zfs_arc_max=134217728
END
update-initramfs -u -k all

zpool create -O atime=off -O relatime=off -o ashift=12 a0 mirror \
    /dev/disk/by-id/wwn-0x5000cca2adc14b40 \
    /dev/disk/by-id/wwn-0x5000cca2adc1adac \
    /dev/disk/by-id/wwn-0x5000cca290ce8481

# zpool attach a0 /dev/disk/by-id/wwn-0x5000cca2adc14b40 /dev/disk/by-id/wwn-0x5000cca290ce8481

zfs allow ajr create,mount a0
```

```
zpool create -O atime=off -O relatime=off a1 \
    /dev/disk/by-partuuid/5bc3addd-452b-4324-ac26-6a8ac3b7dad5

zfs allow ajr create,mount a1

###

DISK1=/dev/disk/by-id/ata-Samsung_SSD_870_EVO_500GB_S6PXNZ0T312157F
DISK2=/dev/disk/by-id/ata-Samsung_SSD_870_EVO_500GB_S6PXNZ0T312240A

zpool create -f \
    -o ashift=12 \
    -o autotrim=on \
    -O acltype=posixacl -O xattr=sa -O dnodesize=auto \
    -O compression=lz4 \
    -O normalization=formD \
    -O atime=off -O relatime=off \
    -O mountpoint=/a2 \
    a2 mirror ${DISK1}-part5 ${DISK2}-part5

zfs allow ajr create,mount a2
```

As `ajr`:
```bash
zfs create a0/r
zfs create a0/v

zfs create a0/r/audio
zfs create a0/r/code
zfs create a0/r/data
zfs create a0/r/datac
zfs create a0/r/edu
zfs create a0/r/game
zfs create a0/r/photo
zfs create a0/r/vault
zfs create a0/r/video
zfs create a0/r/work

zfs create a0/v/bin
zfs create a0/v/data
zfs create a0/v/datac
zfs create a0/v/game
zfs create a0/v/video
zfs create a0/v/kvm
```

As root:
```bash
zfs set sync=disabled a0/v

zfs set compression=lz4 a0/r/datac
zfs set compression=lz4 a0/v/datac

zfs set recordsize=256K a0/r/audio
zfs set recordsize=8K   a0/r/code
zfs set recordsize=128K a0/r/data
zfs set recordsize=128K a0/r/datac
zfs set recordsize=32K  a0/r/edu
zfs set recordsize=16K  a0/r/game
zfs set recordsize=512K a0/r/photo
zfs set recordsize=32K  a0/r/vault
zfs set recordsize=1M   a0/r/video
zfs set recordsize=32K  a0/r/work

zfs set recordsize=16K  a0/v/bin
zfs set recordsize=128K a0/v/data
zfs set recordsize=128K a0/v/datac
zfs set recordsize=16K  a0/v/game
zfs set recordsize=1M   a0/v/video
zfs set recordsize=64k  a0/v/kvm

zfs list -H -o name | grep / | xargs -n1 zfs mount
```

```
zfs create a1/v
zfs create a1/v/bin

zfs create a2/v
zfs create a2/v/bin
```

```
zfs set recordsize=16K  a1/v/bin
zfs set recordsize=16K  a2/v/bin

zfs list -H -o name | grep / | xargs -n1 zfs mount
```

```bash
iostat --human -x 1
arc_summary -s arc
```

Bay A: `wwn-0x5000cca2adc14b40`  
Bay B: `wwn-0x5000cca2adc1adac`  
Bay C: `wwn-0x5000cca290ce8481`

```bash
mkdir /data
setfacl -Rm  u:ajr:rwx,g:ajr:rwx /data
setfacl -Rdm u:ajr:rwx,g:ajr:rwx /data

touch /data/bin
```

-----

### btrfs

```bash
wipefs -a /dev/disk/by-id/wwn-0x5000c500dc989883
wipefs -a /dev/disk/by-id/wwn-0x5000c500dca32ea4
wipefs -a /dev/disk/by-id/wwn-0x5000c500dca53f54

mkfs.btrfs -d raid1 -m raid1 -L a0 \
    /dev/disk/by-id/wwn-0x5000c500dc989883 \
    /dev/disk/by-id/wwn-0x5000c500dca32ea4 \
    /dev/disk/by-id/wwn-0x5000c500dca53f54

blkid /dev/disk/by-id/wwn-0x5000c500dc989883 # Get UUID (not PARTUUID)
echo "UUID=d9e0b0c6-4361-45dc-b79a-d975610c462f /a0 btrfs defaults,nofail,noatime,norelatime 0 0" | tee -a /etc/fstab

mkdir /a0
mount /dev/disk/by-id/wwn-0x5000c500dc989883 /a0

btrfs subvolume create /a0/r
btrfs subvolume create /a0/v
btrfs subvolume create /a0/r/code
btrfs subvolume create /a0/r/data
btrfs subvolume create /a0/r/datac
btrfs subvolume create /a0/r/edu
btrfs subvolume create /a0/r/media
btrfs subvolume create /a0/r/photo
btrfs subvolume create /a0/r/vault
btrfs subvolume create /a0/r/work
btrfs subvolume create /a0/v/bin
btrfs subvolume create /a0/v/data
btrfs subvolume create /a0/v/datac
btrfs subvolume create /a0/v/game

setfacl -Rm  u:ajr:rwx,g:ajr:rwx /a0/*
setfacl -Rdm u:ajr:rwx,g:ajr:rwx /a0/*
```

-----

### mdadm ext4

```bash
wipefs -a /dev/disk/by-id/wwn-0x5000c500dc989883
wipefs -a /dev/disk/by-id/wwn-0x5000c500dca32ea4
wipefs -a /dev/disk/by-id/wwn-0x5000c500dca53f54

mdadm --create /dev/md0 --level=1 --raid-devices=3 /dev/disk/by-id/wwn-0x5000c500dc989883 /dev/disk/by-id/wwn-0x5000c500dca32ea4 /dev/disk/by-id/wwn-0x5000c500dca53f54

parted /dev/md0 mklabel gpt
parted /dev/md0 mkpart primary 0% 100%
parted /dev/md0 name 1 a0p

mkfs.ext4 /dev/md0p1

mdadm --detail --scan | tee -a /etc/mdadm/mdadm.conf

mkdir /a0

blkid /dev/md0p1 # Get UUID (not PARTUUID)
echo "UUID=7423c147-f7c2-447d-b0c1-eccfd95b94c2 /a0 ext4 defaults,nofail,noatime,norelatime 0 0" | tee -a /etc/fstab
```

-----

`rsync -hcvrtP -e "ssh -T -c aes128-gcm@openssh.com -o Compression=no -x" hhnas1:/file1/photos/.../ .`

-----

\.Trash-\d+
target/debug
target/release
target/aarch64-.*
target/arm-.*
target/armv7-.*
target/i686-.*
target/wasm32-.*
target/wasm64-.*
target/x86_64-.*


\.Trash-\d+
target\\debug
target\\release
target\\aarch64-.*
target\\arm-.*
target\\armv7-.*
target\\i686-.*
target\\wasm32-.*
target\\wasm64-.*
target\\x86_64-.*


.*\\\.Trash-\d+
.*\\target\\debug
.*\\target\\release
.*\\target\\aarch64-.*
.*\\target\\arm-.*
.*\\target\\armv7-.*
.*\\target\\i686-.*
.*\\target\\wasm32-.*
.*\\target\\wasm64-.*
.*\\target\\x86_64-.*

