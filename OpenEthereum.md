```bash
apt install acl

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