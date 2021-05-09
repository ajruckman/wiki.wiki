```bash
apt install acl

/etc/fstab:
-----
defaults,acl
-----
```

```bash
groupadd -g 500 crypto
useradd  -u 500 -m crypto

usermod -a -G crypto dmz3admin

mkdir /opt/oe

chown v:v /opt/crypto
chmod g+s /opt/crypto

setfacl -R -b /opt/crypto
setfacl -R -d -m user:v:rwx,group:crypto:rwx /opt/crypto
setfacl -R    -m user:v:rwx,group:crypto:rwx /opt/crypto
```