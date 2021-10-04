```bash
systemctl mask sleep.target suspend.target hibernate.target hybrid-sleep.target
```

```bash
wget https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2004/x86_64/cuda-ubuntu2004.pin
mv cuda-ubuntu2004.pin /etc/apt/preferences.d/cuda-repository-pin-600
wget https://developer.download.nvidia.com/compute/cuda/11.4.0/local_installers/cuda-repo-ubuntu2004-11-4-local_11.4.0-470.42.01-1_amd64.deb
dpkg -i cuda-repo-ubuntu2004-11-4-local_11.4.0-470.42.01-1_amd64.deb
apt-key add /var/cuda-repo-ubuntu2004-11-4-local/7fa2af80.pub
apt update
apt -y install cuda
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

```bash
lxc exec dl0 -- bash

# https://www.anaconda.com/products/individual
wget https://repo.anaconda.com/archive/Anaconda3-2021.05-Linux-x86_64.sh
chmod +x Anaconda3-2021.05-Linux-x86_64.sh
./Anaconda3-2021.05-Linux-x86_64.sh

# Install to: /opt/anaconda3
# Exit bash and re-enter

mkdir /opt/vqgan
cd vqgan
git clone https://github.com/nerdyrodent/VQGAN-CLIP .

conda create --name vqgan python=3.9
conda activate vqgan

pip install torch==1.9.0+cu111 torchvision==0.10.0+cu111 torchaudio==0.9.0 -f https://download.pytorch.org/whl/torch_stable.html
pip install ftfy regex tqdm omegaconf pytorch-lightning IPython kornia imageio imageio-ffmpeg einops torch_optimizer
pip install taming-transformers

# Only necessary for sflckr, coco, etc.
pip install transformers==4.9.1

git clone https://github.com/openai/CLIP
git clone https://github.com/CompVis/taming-transformers.git
```

```bash
mkdir /opt/datasets
cd /opt/datasets

curl -L -o vqgan_imagenet_f16_16384.yaml -C - 'http://mirror.io.community/blob/vqgan/vqgan_imagenet_f16_16384.yaml' #ImageNet 16384
curl -L -o vqgan_imagenet_f16_16384.ckpt -C - 'http://mirror.io.community/blob/vqgan/vqgan_imagenet_f16_16384.ckpt' #ImageNet 16384

curl -L -o sflckr.yaml -C - 'https://heibox.uni-heidelberg.de/d/73487ab6e5314cb5adba/files/?p=%2Fconfigs%2F2020-11-09T13-31-51-project.yaml&dl=1' #S-FLCKR
curl -L -o sflckr.ckpt -C - 'https://heibox.uni-heidelberg.de/d/73487ab6e5314cb5adba/files/?p=%2Fcheckpoints%2Flast.ckpt&dl=1' #S-FLCKR

ln -s /opt/datasets/* /opt/vqgan

# Wrapper to use Conda interpreter remotely in PyCharm
tee _env.sh <<END
#!/usr/bin/env bash
source /opt/anaconda3/etc/profile.d/conda.sh
conda activate vqgan
python "\$@"
END
chmod +x _env.sh

# Stuff for web API
pip install dotmap
pip install flask
```

```bash
python3 generate.py -conf /opt/datasets/vqgan_imagenet_f16_16384.yaml -ckpt /opt/datasets/vqgan_imagenet_f16_16384.ckpt -s 128 128 -i 150 -p 'moon'
python3 generate.py -conf /opt/datasets/sflckr.yaml -ckpt /opt/datasets/sflckr.ckpt -s 128 128 -i 150 -p 'moon'
```

```bash
lxc exec dl0 -- bash
chmod 0600 /etc/ssh/ssh_host_*_key
systemctl start sshd

# Copy id_rsa.pub to /root/.ssh/authorized_keys
```

```bash
lxc config device add dl0 port5022tcp proxy listen=tcp:0.0.0.0:5022 connect=tcp:127.0.0.1:22
lxc config device add dl0 port5080tcp proxy listen=tcp:0.0.0.0:5080 connect=tcp:127.0.0.1:80
ufw allow 5022/tcp
ufw allow 5080/tcp
```

-----

```bash
apt install nginx acl

# Mount / with acl in /etc/fstab

groupadd -g 500 easybot
useradd  -g 500 -m easybot
usermod  -a -G easybot easybot
usermod  -a -G easybot azureuser

mkdir /opt/vqgan
chown easybot:easybot /opt/vqgan
chmod g+s /opt/vqgan
setfacl -R -b /opt/vqgan
setfacl -R -d -m user:easybot:rwx,group:easybot:rwx /opt/vqgan
setfacl -R    -m user:easybot:rwx,group:easybot:rwx /opt/vqgan

mkdir /opt/datasets
chown easybot:easybot /opt/datasets
chmod g+s /opt/datasets
setfacl -R -b /opt/datasets
setfacl -R -d -m user:easybot:rwx,group:easybot:rwx /opt/datasets
setfacl -R    -m user:easybot:rwx,group:easybot:rwx /opt/datasets

su - easybot
/opt/anaconda3/bin/conda init
exit
su - easybot

# -> Install VQGAN

tee /opt/vqgan/serve.sh << END
#!/bin/bash
. "/opt/anaconda3/etc/profile.d/conda.sh"
conda activate vqgan
python -u serve.py
END
chmod +x /opt/vqgan/serve.sh
```

```bash
systemctl mask systemd-networkd-wait-online.service
systemctl mask cloud-init.service
systemctl mask cloud-init-local.service
systemctl disable apt-daily.service
systemctl disable apt-daily-upgrade.service
```

```bash
tee /etc/systemd/system/vqgan-serve.service << END
[Unit]
Description=Launch VQGAN API server
After=network.target

[Service]
Type=simple
WorkingDirectory=/opt/vqgan/
ExecStart=/opt/vqgan/serve.sh
User=easybot
Group=easybot

[Install]
WantedBy=default.target
END

systemctl enable vqgan-serve
systemctl start vqgan-serve && journalctl -fu vqgan-serve

```