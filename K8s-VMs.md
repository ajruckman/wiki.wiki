```bash
# Install Ubuntu Server. Create a RAID1 array on SATA 1 and 2.

sysctl -w net.ipv4.ip_forward=1
echo "net.ipv4.ip_forward=1" >> /etc/sysctl.conf

parted /dev/sda print
parted -a optimal /dev/sda mkpart data1 (73.0GB?) 100%

parted /dev/sdb print
parted -a optimal /dev/sdb mkpart data1 (73.0GB?) 100%

mdadm --create --verbose /dev/md64 --level=1 --raid-devices=2 \
  /dev/disk/by-id/ata-Samsung_SSD_870_EVO_500GB_S6PXNM0TB55687P-part3 \
  /dev/disk/by-id/ata-Samsung_SSD_870_EVO_500GB_S6PXNZ0T312238N-part3

mkfs.ext4 -F /dev/md64

blkid /dev/md64p1 # Get UUID (not PARTUUID)
echo "UUID=1f90d149-bcb9-4d97-bd23-b4101962f90d /data1 ext4 defaults,nofail,noatime,norelatime 0 0" | tee -a /etc/fstab
systemctl daemon-reload

mkdir /data1
mount /data1

setfacl -Rm  u:v:rwx,g:v:rwx /data1
setfacl -Rdm u:v:rwx,g:v:rwx /data1
```

```bash
cat > /usr/local/bin/k8s-tap.sh << EOF
#!/bin/bash

for l in "300" "301"
do
  for v in "k8s-ctrl1" "k8s-node1"
  do
    echo \$v-\$l
    ovs-vsctl del-port vsbr0 \$v-\$l
    ip tuntap del mode tap \$v-\$l
  
    ip tuntap add dev \$v-\$l mode tap user v
    ovs-vsctl add-port vsbr0 \$v-\$l tag=\$l
    ip link set dev \$v-\$l up
    ip link set dev \$v-\$l mtu 1500
    echo ""
  done
done
EOF

chmod +x /usr/local/bin/k8s-tap.sh

cat > /etc/systemd/system/k8s-tap.service << EOF
[Unit]
Description=Create TAP interfaces for K8s VMs
After=network.target

[Service]
Type=oneshot
User=root
ExecStart=/usr/local/bin/k8s-tap.sh

[Install]
WantedBy=multi-user.target
EOF

systemctl enable k8s-tap.service
/usr/local/bin/k8s-tap.sh
```

```
# Helpful commands
ovs-vsctl list-br
ovs-vsctl list-ports vsbr0
ovs-appctl bond/show vsbond0
```

```bash
su - v
cd /data1/

mkdir vm
mkdir vm/k8s-ctrl1

cd vm/k8s-ctrl1
qemu-img create -f qcow2 k8s-ctrl1-root.qcow2 32G

wget https://cdn.download.clearlinux.org/image/OVMF.fd

# Install

qemu-system-x86_64 \
  -enable-kvm -bios OVMF.fd -cpu host -vga none -nographic -device virtio-rng-pci -debugcon file:debug.log -global isa-debugcon.iobase=0x402 \
  -smp 2,sockets=1,cores=1,threads=2 \
  -m 2048 \
  -hda "k8s-ctrl1-root.qcow2" \
  -cdrom "../clear-37860-live-server.iso" \
  -netdev tap,id=k8s-ctrl1-300,ifname=k8s-ctrl1-300,script=no,downscript=no \
  -device e1000,netdev=k8s-ctrl1-300,mac=52:54:00:98:fe:21 \
  -netdev tap,id=k8s-ctrl1-301,ifname=k8s-ctrl1-301,script=no,downscript=no \
  -device e1000,netdev=k8s-ctrl1-301,mac=52:54:00:49:33:8a \
  -boot d

# In guest

stty rows 43 cols 132

# After reboot, to get back to host: Ctrl+A X

# Run

qemu-system-x86_64 ... # same as above, but remove ISO and add `-boot c`

# In guest

stty rows 43 cols 132

#####
mkdir -p /etc/NetworkManager/conf.d/
cat > /etc/NetworkManager/conf.d/50-unmanaged.conf << EOF
[keyfile]
unmanaged-devices=mac:52:54:00:98:fe:21;mac:52:54:00:49:33:8a
EOF
systemctl disable NetworkManager
systemctl mask NetworkManager
#####
mkdir /etc/systemd/network/
cat > /etc/systemd/network/50-static-300.network << EOF
[Match]
MACAddress=52:54:00:98:fe:21
[Network]
Address=10.3.0.193/24
Gateway=10.3.0.1
DNS=10.0.0.5
Domains=tc.ruckman.dev
EOF
cat > /etc/systemd/network/50-static-301.network << EOF
[Match]
MACAddress=52:54:00:49:33:8a
[Network]
Address=10.3.1.52/24
Gateway=10.3.1.1
DNS=10.0.0.5
Domains=tc.ruckman.dev
EOF
systemctl restart systemd-networkd
#####

networkctl
networkctl status

swupd bundle-add network-basic

# Follow steps: https://github.com/clearlinux/clear-linux-documentation/blob/master/source/tutorials/kubernetes.rst#id131

MASTER_IP=10.3.0.193 /usr/share/clr-k8s-examples/create_stack.sh minimal
```

```bash
qemu-img create -f qcow2 k8s-node1-root.qcow2 32G

qemu-system-x86_64 \
  -enable-kvm -bios OVMF.fd -cpu host -vga none -nographic -device virtio-rng-pci -debugcon file:debug.log -global isa-debugcon.iobase=0x402 \
  -smp 8,sockets=1,cores=4,threads=2 \
  -m 32768 \
  -hda "k8s-node1-root.qcow2" \
  -cdrom "../clear-37860-live-server.iso" \
  -netdev tap,id=k8s-node1-300,ifname=k8s-node1-300,script=no,downscript=no \
  -device e1000,netdev=k8s-node1-300,mac=52:54:00:13:14:66 \
  -netdev tap,id=k8s-node1-301,ifname=k8s-node1-301,script=no,downscript=no \
  -device e1000,netdev=k8s-node1-301,mac=52:54:00:6a:d3:cd \
  -boot d

...

#####
mkdir -p /etc/NetworkManager/conf.d/
cat > /etc/NetworkManager/conf.d/50-unmanaged.conf << EOF
[keyfile]
unmanaged-devices=mac:52:54:00:13:14:66;mac:52:54:00:6a:d3:cd
EOF
systemctl disable NetworkManager
systemctl mask NetworkManager
#####
mkdir /etc/systemd/network/
cat > /etc/systemd/network/50-static-300.network << EOF
[Match]
MACAddress=52:54:00:13:14:66
[Network]
DHCP=none
Address=10.3.0.186/24
Gateway=10.3.0.1
DNS=10.0.0.5
Domains=tc.ruckman.dev
EOF
cat > /etc/systemd/network/50-static-301.network << EOF
[Match]
MACAddress=52:54:00:6a:d3:cd
[Network]
DHCP=none
Address=10.3.1.87/24
Gateway=10.3.1.1
DNS=10.0.0.5
Domains=tc.ruckman.dev
EOF
systemctl restart systemd-networkd
#####
```

```bash
#####
cat > /etc/systemd/system/vm-k8s-ctrl1.service << EOF
[Unit]
Description=Start k8s-ctrl1 in tmux

[Service]
Type=forking
User=v
WorkingDirectory=/data1/vm/k8s-ctrl1/
ExecStart=/usr/bin/tmux new-session -d -s k8s-ctrl1 /bin/bash -c "/data1/vm/k8s-ctrl1/start.sh"

[Install]
WantedBy=network-online.target
EOF
#####
cat > /etc/systemd/system/vm-k8s-node1.service << EOF
[Unit]
Description=Start k8s-node1 in tmux

[Service]
Type=forking
User=v
WorkingDirectory=/data1/vm/k8s-node1/
ExecStart=/usr/bin/tmux new-session -d -s k8s-node1 /bin/bash -c "/data1/vm/k8s-node1/start.sh"

[Install]
WantedBy=network-online.target
EOF
#####

systemctl enable --now vm-k8s-ctrl1.service
systemctl enable --now vm-k8s-node1.service
```
---

```
udevadm info -a -n /dev/disk/by-id/nvme-WD_Blue_SN570_500GB_22412C807433
udevadm info -a -n /dev/disk/by-id/nvme-WD_Blue_SN570_500GB_220628804648

cat > /etc/udev/rules.d/99-v-disks.rules << EOF
SUBSYSTEM=="block", ATTRS{wwid}=="eui.e8238fa6bf530001001b448b4e8130c0", ACTION=="add", RUN+="/bin/setfacl -m u:v:rw- /dev/disk/by-id/nvme-WD_Blue_SN570_500GB_22412C807433"
SUBSYSTEM=="block", ATTRS{wwid}=="eui.e8238fa6bf530001001b448b45cda69c", ACTION=="add", RUN+="/bin/setfacl -m u:v:rw- /dev/disk/by-id/nvme-WD_Blue_SN570_500GB_220628804648"
EOF
```

```
apt install zfsutils-linux

zpool create data2 mirror \
    /dev/disk/by-id/nvme-WD_Blue_SN570_500GB_22412C807433 \
    /dev/disk/by-id/nvme-WD_Blue_SN570_500GB_220628804648

kubectl apply -f https://openebs.github.io/charts/openebs-operator-lite.yaml -f https://openebs.github.io/charts/openebs-lite-sc.yaml
```
