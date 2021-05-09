```bash
apt install acl unzip

/etc/fstab:
-----
defaults,acl
-----
```

```bash
groupadd -g 500 crypto
useradd  -u 500 -g 500 -m crypto

chsh --shell /bin/bash crypto

usermod -a -G crypto dmz3admin

mkdir /opt/oe

chown crypto:crypto /opt/oe
chmod g+s /opt/oe

setfacl -R -b /opt/oe
setfacl -R -d -m user:crypto:rwx,group:crypto:rwx /opt/oe
setfacl -R    -m user:crypto:rwx,group:crypto:rwx /opt/oe
```

```bash
cd /opt/oe
wget https://github.com/openethereum/openethereum/releases/download/v3.2.5/openethereum-linux-v3.2.5.zip
unzip openethereum-linux-v3.2.5.zip
```

```bash
tee /etc/systemd/system/openethereum.service << END
[Unit]
Description=OpenEthereum Daemon
After=network.target

[Service]
User=crypto
Group=crypto
ExecStart=/opt/oe/openethereum -d /opt/oe/data --allow-ips=public --no-discovery --db-compaction=ssd --pruning=fast --cache-size=65536 --ws-hosts=127.0.0.1
Restart=on-failure

KillSignal=SIGTERM
TimeoutStopSec=300

[Install]
WantedBy=default.target
END

systemctl enable openethereum.service
systemctl start  openethereum.service
```