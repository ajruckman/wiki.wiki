```
sysctl -w net.ipv4.ip_forward=1
echo "net.ipv4.ip_forward=1" >> /etc/sysctl.conf
```


```
cat > /usr/local/bin/k8s-tap.sh << EOF
#!/bin/bash

ovs-vsctl del-port vsbr0 vnic-k8s-ctrl1
ip tuntap del mode tap vnic-k8s-ctrl1

ip tuntap add dev vnic-k8s-ctrl1 mode tap user v
ovs-vsctl add-port vsbr0 vnic-k8s-ctrl1 tag=300
ip link set dev vnic-k8s-ctrl1 up
ip link set dev vnic-k8s-ctrl1 mtu 1500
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
su - v

mkdir vm
mkdir vm/k8s-ctrl1

cd vm/k8s-ctrl1
qemu-img create -f qcow2 k8s-ctrl1-root.qcow2 32G

wget https://cdn.download.clearlinux.org/image/OVMF.fd

# Install

qemu-system-x86_64 \
  -enable-kvm -bios OVMF.fd -cpu host -vga none -nographic -device virtio-rng-pci -debugcon file:debug.log -global isa-debugcon.iobase=0x402 \
  -smp sockets=1,cpus=4,cores=2 \
  -m 1024 \
  -hda "k8s-ctrl1-root.qcow2" \
  -cdrom "clear-37860-live-server.iso" \
  -netdev tap,id=vnic-k8s-ctrl1,ifname=vnic-k8s-ctrl1,script=no,downscript=no \
  -device e1000,netdev=vnic-k8s-ctrl1,mac=52:54:00:34:18:59 \
  -boot d

# In guest

stty rows 43 cols 132

# After reboot, to get back to host: Shift+X A

# Run

qemu-system-x86_64 \
  -enable-kvm -bios OVMF.fd -cpu host -vga none -nographic -device virtio-rng-pci -debugcon file:debug.log -global isa-debugcon.iobase=0x402 \
  -smp sockets=1,cpus=4,cores=2 \
  -m 1024 \
  -hda "k8s-ctrl1-root.qcow2" \
  -netdev tap,id=vnic-k8s-ctrl1,ifname=vnic-k8s-ctrl1,script=no,downscript=no \
  -device e1000,netdev=vnic-k8s-ctrl1,mac=52:54:00:34:18:59 \
  -boot c

# In guest

stty rows 43 cols 132

mkdir /etc/systemd/network/
cat > /etc/systemd/network/50-static.network << EOF
[Match]
MACAddress=52:54:00:34:18:59

[Network]
Address=10.3.0.125/24
Gateway=10.3.0.1
DNS=10.0.0.5
Domains=tc.ruckman.dev
EOF

systemctl restart systemd-networkd
networkctl
networkctl status

swupd bundle-add network-basic
```