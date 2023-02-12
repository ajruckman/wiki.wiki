unxz clear-37860-kvm.img.xz

```
sysctl -w net.ipv4.ip_forward=1

tee -a /etc/sysctl.conf << EOF
net.ipv4.ip_forward=1
EOF
```

/etc/netplan/00-installer-config.yaml:
```
network:
  version: 2

  ethernets:
    enp5s0:
      dhcp4: false
      addresses:
        - 10.1.3.171/24
      nameservers:
        search: [ tc.ruckman.dev ]
        addresses:
          - 10.0.0.5
      routes:
        - to: 10.0.0.1/8
          via: 10.1.3.1
        - to: 0.0.0.0/0
          via: 10.1.3.1
    enp8s0f0:
      optional: true
    enp8s0f1:
      optional: true
    enp9s0f0:
      optional: true
    enp9s0f1:
      optional: true
```

```
apt install vlan apt install openvswitch-switch

ovs-vsctl add-br vsbr0
ovs-vsctl add-bond vsbr0 vsbond0 enp8s0f0 enp8s0f1 enp9s0f0 enp9s0f1 vlan_mode=trunk trunks=300,301,302,303 bond_mode=balance-slb
```

qemu-system-x86_64 \
    -name 'k8s-ctrl0' \
    -m 2048 \
    -enable-kvm \
    -snapshot \
    -nodefaults \
    -nographic \
    -net nic,model=virtio \
    -net user,hostfwd=tcp:127.0.0.1:10022-:22 \
    -drive if=virtio,media=disk,index=0,file=clear-37860-kvm.img
