References:
- https://ubuntu.com/server/docs/service-sssd
- http://www.pascal-hacker.de/info/it/sw/ubuntu/pdc.htm

```bash
sudo apt install krb5-user samba sssd chrony
# > Enter HB.RUCKMAN.DEV when prompted
```

`/etc/chrony/chrony.conf`:
```
#pool ...
#pool ...
server hbdc1.hb.ruckman.dev
server hbdc2.hb.ruckman.dev
```

`/etc/samba/smb.conf`:
```yaml
[global]
   workgroup = HB
   client signing = yes
   client use spnego = yes
   kerberos method = secrets and keytab
   realm = HB.RUCKMAN.DEV
   security = ads
```

`/etc/sssd/sssd.conf`:
```yaml
[sssd]
services = nss, pam
config_file_version = 2
domains = HB.RUCKMAN.DEV

[domain/HB.RUCKMAN.DEV]
id_provider = ad
access_provider = ad

override_homedir = /home/%d/%u
```

```bash
sudo chown root:root /etc/sssd/sssd.conf
sudo chmod 600 /etc/sssd/sssd.conf
```

`/etc/hosts`:
```
10.3.1.12 adtest.ruckman.dev adtest
```

`visudo`:
```
%domain\ admins ALL=(ALL:ALL) ALL
```

```bash
sudo net groupmap add sid=S-1-5-32-546 unixgroup=nogroup type=builtin

sudo systemctl restart chrony.service
sudo systemctl restart smbd.service nmbd.service 
sudo systemctl start sssd.service

sudo kinit Administrator
sudo klist
sudo net ads join -k

### To reset net caches
### https://serverfault.com/a/505700
systemctl stop chrony smbd nmbd sssd
net cache flush
rm -f /var/lib/samba/*.tdb
rm -f /var/lib/samba/group_mapping.ldb
systemctl restart chrony smbd nmbd sssd
```