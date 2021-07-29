```bash
lxc launch ubuntu:21.04 dl0 -s pool0
lxc network attach net0 dl0 eth0
lxc config device set dl0 eth0 ipv4.address 10.90.10.11
lxc restart dl0
```