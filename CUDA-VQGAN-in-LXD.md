```bash
systemctl mask sleep.target suspend.target hibernate.target hybrid-sleep.target
```

```bash
wget https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2004/x86_64/cuda-ubuntu2004.pin
sudo mv cuda-ubuntu2004.pin /etc/apt/preferences.d/cuda-repository-pin-600
wget https://developer.download.nvidia.com/compute/cuda/11.4.0/local_installers/cuda-repo-ubuntu2004-11-4-local_11.4.0-470.42.01-1_amd64.deb
dpkg -i cuda-repo-ubuntu2004-11-4-local_11.4.0-470.42.01-1_amd64.deb
apt-key add /var/cuda-repo-ubuntu2004-11-4-local/7fa2af80.pub
apt-get update
apt-get -y install cuda
```

```bash
lxc launch ubuntu:21.04 dl0 -s pool0
lxc network attach net0 dl0 eth0
lxc config device set dl0 eth0 ipv4.address 10.90.10.11
lxc restart dl0
```

```bash
lxc exec dl0 -- /bin/bash

echo net.ipv6.conf.all.disable_ipv6=1 | tee -a /etc/sysctl.conf
echo net.ipv6.conf.default.disable_ipv6=1 | tee -a /etc/sysctl.conf
sysctl -w net.ipv6.conf.all.disable_ipv6=1
sysctl -w net.ipv6.conf.default.disable_ipv6=1
```

```bash
lxc config device add dl0 gpu gpu
lxc exec dl0 -- nvidia-smi

lxc stop dl0
lxc snapshot dl0 base

#lxc delete dl0/base
#lxc restore dl0 base
```