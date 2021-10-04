This guide boots a minimal Ubuntu installation. This installation does nothing on boot, so this is pretty useless by itself, except as an ephemeral workstation.

Purpose-built application servers are created by deriving this base installation to run additional services on startup. It is best practice to keep the derived images as minimalistic as possible.

Additional programs and services should be stored as IAC that images dynamically run at boot. This allows the base image to stay very static. The startup code can be modified and updated without altering the base image.

### Create flat Ubuntu install

```bash
debootstrap --arch amd64 bionic /opt/ubuntu/bionic
```

`/opt/ubuntu/bionic/etc/fstab`:
```
10.0.5.1:/opt/ubuntu/bionic / nfs4 defaults 0 0
/proc    /proc    proc    defaults   0 0
/sysfs   /sys     sysfs   defaults   0 0

tmpfs   /tmp        tmpfs       defaults,size=1g                                    0    0
tmpfs   /var/log    tmpfs       defaults,nosuid,nodev,noatime,mode=0755,size=5%     0    0
```

Activate the flat Ubuntu installation:
```bash
chroot /opt/ubuntu/bionic
mount /proc
```

### Begin commands inside chroot

`/etc/systemd/resolved.conf`:
```
[Resolve]
DNS=1.1.1.1 1.0.0.1
```

```bash
apt install vim
```

`/etc/hostname`:
```
hh-diskless-template # This will be set later with random_name
```

`/etc/apt/sources.list`:
```
deb http://in.archive.ubuntu.com/ubuntu/ bionic main restricted universe multiverse
deb http://in.archive.ubuntu.com/ubuntu/ bionic-updates main restricted universe multiverse
deb http://in.archive.ubuntu.com/ubuntu/ bionic-backports main restricted universe multiverse
deb http://security.ubuntu.com/ubuntu bionic-security main restricted universe multiverse
```

```bash
apt update
apt upgrade

apt install linux-image-generic

### note for iPXE
ls -l /initrd.img
ls -l /vmlinuz
chmod +r /boot/*

apt install overlayroot
```

`/etc/overlayroot.conf`:
```
overlayroot="tmpfs" # OMIT for first boot? Else, update-initramfs -u after installing overlayroot?
```

```bash
useradd -m aj
usermod -aG sudo aj
passwd aj
chsh -s /bin/bash aj

umount /proc
exit
```

### End commands inside chroot; Ctrl+A+D to exit

iPXE boot script:
```bash
#!ipxe

:retry
ifconf || goto retry

set ADDRESS 10.0.0.2
set NFSPATH /opt/ubuntu

kernel nfs://${ADDRESS}${NFSPATH}/bionic/boot/vmlinuz-4.15.0-29-generic
initrd nfs://${ADDRESS}${NFSPATH}/bionic/boot/initrd.img-4.15.0-29-generic

imgargs vmlinuz-4.15.0-29-generic initrd=initrd.img-4.15.0-29-generic root=/dev/nfs nfsroot=${ADDRESS}:${NFSPATH}/bionic

boot || reboot
```

Generate `/var/www/html/ipxe/menu.ipxe` with `iPXEGen.go` while in `/var/www/html/ipxe/iso`.

### Create NFS share

`/etc/exports`:
```lisp
/opt/ubuntu 10.0.0.0/16(ro,sync,no_wdelay,insecure_locks,no_root_squash,no_subtree_check,insecure)
```

### Setup dnsmasq to serve iPXE. MAC addresses set to use `diskless` will all be redirected to iPXE on NGINX at boot.  

In addition to the other `dnsmasq.d` config files defined in `guides/dnsmasq.txt`:
```ini
enable-tftp
tftp-root=/var/lib/tftpboot

dhcp-userclass=set:ipxe,iPXE

dhcp-match=set:x86,option:client-arch,0
dhcp-match=set:efi,option:client-arch,7

dhcp-mac=set:diskless,84:2b:2b:20:4b:69			### Repeat for other MACs
dhcp-mac=set:diskless,84:2b:2b:20:4b:6b
dhcp-mac=set:diskless,84:2b:2b:20:4b:6d
dhcp-mac=set:diskless,84:2b:2b:20:4b:6f

dhcp-boot=tag:!ipxe,tag:efi,ipxe.efi
dhcp-boot=tag:!ipxe,tag:x86,undionly.kpxe

dhcp-boot=tag:ipxe,tag:diskless,http://10.0.0.2/ipxe/diskless.ipxe
dhcp-boot=tag:ipxe,tag:!diskless,http://10.0.0.2/ipxe/menu.ipxe
```

### Finish up

```bash
make clean
make bin/undionly.kpxe EMBED=./nfsboot.ipxe
make bin-x86_64-efi/ipxe.efi EMBED=./nfsboot.ipxe

cp bin/undionly.kpxe /var/lib/tftpboot
cp bin-x86_64-efi/ipxe.efi /var/lib/tftpboot/
```

Set `Next Server` to 10.0.5.1 and `Boot File Name` to `undionly.kpxe` in MikroTik if proxying DHCP.

Enable NFS support in iPXE by cloning repository and compiling, and changing `#undef` to `#define` for `DOWNLOAD_PROTO_NFS` in `/ipxe/src/config/general.h`; see http://ipxe.org/gsoc/nfs

### Build file `/opt/randomname` to randomize hostname at boot

OLD: From source code here: https://github.com/moby/moby/tree/master/pkg/namesgenerator

NEW: `go get github.com/docker/docker/pkg/namesgenerator`

Update the `fmt` string at the bottom to `"hh-diskless-%s-%s" `

Add `rand.Seed(time.Now().UnixNano())`

`/etc/systemd/system/randomname.service`:
```ini
[Unit]
Description=Generate a random hostname
Wants=network-pre.target
Before=network-pre.target

[Service]
ExecStart=/bin/bash -c "/bin/hostname $( /opt/randomname )"
Type=oneshot
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
```

`/opt/netinit.sh`:
```bash
#!/bin/bash

for i in $( find /sys/class/net -type l ); do

        ip link set $( basename $i ) up

        # If plugged in
        if [ $( cat $i/carrier ) = "1" ]; then

                # Check the output of 'ip -4 addr show' for an IPv4 address
                ip=$( ip -4 addr show $( basename $i ) | grep -Po 'inet \K[\d.]+' )

                # If there isn't one, run DHCP
                if [[ -z $ip ]]; then
                        echo "$( basename $i ) is down, starting dhclient"
                        dhclient -v -r $( basename $i ) &
                        dhclient -v    $( basename $i ) &
                fi
        fi
        
done
```

`/etc/systemd/system/netinit.service`:
```ini
[Unit]
Description=Set all DOWN interfaces to UP and run dhclient on any connected interface without an IP
After=syslog.target network.target network-online.target

[Service]
ExecStart=/bin/bash /opt/netinit.sh
Type=oneshot
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
```

Set MIME type for .ipxe files in NGINX.