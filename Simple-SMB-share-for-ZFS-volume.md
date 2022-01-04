```bash
useradd a0usr
smbpasswd -a a0usr

zfs set acltype=posixacl a0/r
zfs set xattr=sa         a0/r

setfacl -Rm  u:ajr:rwx,g:ajr:rwx,u:a0usr:rwx,g:a0usr:rwx /a0/r
setfacl -Rdm u:ajr:rwx,g:ajr:rwx,u:a0usr:rwx,g:a0usr:rwx /a0/r
```

`/etc/smb.conf`:
```
[global]
   ...
   map to guest = never
   usershare allow guests = no

[a0-r]
   path = /a0/r/
   inherit permissions = yes
   valid users = a0usr
   read only = no
   hosts allow = 10.90.1.1/24
```