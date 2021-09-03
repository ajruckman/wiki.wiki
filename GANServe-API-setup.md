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
apt install nginx acl

# Mount / with acl in /etc/fstab

groupadd -g 500 easybot
useradd  -g 500 -m easybot
usermod  -a -G easybot easybot
usermod  -a -G easybot azureuser

mkdir /opt/ganserve
chown easybot:easybot /opt/ganserve
chmod g+s /opt/ganserve
setfacl -R -b /opt/ganserve
setfacl -R -d -m user:easybot:rwx,group:easybot:rwx /opt/ganserve
setfacl -R    -m user:easybot:rwx,group:easybot:rwx /opt/ganserve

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

# -> Install GANServe

tee /opt/ganserve/serve.sh << END
#!/bin/bash
. "/opt/anaconda3/etc/profile.d/conda.sh"
conda activate ganserve
python -u web.py
END
chmod +x /opt/ganserve/serve.sh
```

```bash
systemctl mask systemd-networkd-wait-online.service
systemctl mask cloud-init.service
systemctl mask cloud-init-local.service
systemctl disable apt-daily.service
systemctl disable apt-daily-upgrade.service
```

```bash
tee /etc/systemd/system/ganserve.service << END
[Unit]
Description=Launch GANServe server
After=network.target

[Service]
Type=simple
WorkingDirectory=/opt/ganserve/
ExecStart=/opt/ganserve/serve.sh
User=easybot
Group=easybot

[Install]
WantedBy=default.target
END

systemctl enable ganserve
systemctl start ganserve && journalctl -fu ganserve

```