```
user@server:home# lxd init
Would you like to use LXD clustering? (yes/no) [default=no]: 
Do you want to configure a new storage pool? (yes/no) [default=yes]: no
Would you like to connect to a MAAS server? (yes/no) [default=no]: 
Would you like to create a new local network bridge? (yes/no) [default=yes]: no
Would you like to configure LXD to use an existing bridge or host interface? (yes/no) [default=no]: 
Would you like the LXD server to be available over the network? (yes/no) [default=no]: 
Would you like stale cached images to be updated automatically? (yes/no) [default=yes] no
Would you like a YAML "lxd init" preseed to be printed? (yes/no) [default=no]: yes
config:
  images.auto_update_interval: "0"
networks: []
storage_pools: []
profiles:
- config: {}
  description: ""
  devices: {}
  name: default
projects: []
cluster: null
```

```bash
lxc network create net0 --type=bridge ipv4.nat=true ipv4.address=10.90.10.1/24 ipv6.address=none
ufw allow in on net0
ufw allow out on net0

sudo ufw allow in on net0
sudo ufw route allow in on net0

echo net.ipv6.conf.all.disable_ipv6=1 | tee -a /etc/sysctl.conf
echo net.ipv6.conf.default.disable_ipv6=1 | tee -a /etc/sysctl.conf
sysctl -w net.ipv6.conf.all.disable_ipv6=1
sysctl -w net.ipv6.conf.default.disable_ipv6=1

mkdir /opt/cont/pool0
lxc storage create pool0 dir source=/opt/cont/pool0

lxc launch ubuntu:20.04 pg0 -s pool0
lxc network attach net0 pg0 eth0
lxc config device set pg0 eth0 ipv4.address 10.90.10.10
```

```bash
lxc exec pg0 -- /bin/bash

echo net.ipv6.conf.all.disable_ipv6=1 | tee -a /etc/sysctl.conf
echo net.ipv6.conf.default.disable_ipv6=1 | tee -a /etc/sysctl.conf
sysctl -w net.ipv6.conf.all.disable_ipv6=1
sysctl -w net.ipv6.conf.default.disable_ipv6=1

sh -c 'echo "deb http://apt.postgresql.org/pub/repos/apt $(lsb_release -cs)-pgdg main" > /etc/apt/sources.list.d/pgdg.list'
wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | apt-key add -
apt-get update
apt-get -y install postgresql
```