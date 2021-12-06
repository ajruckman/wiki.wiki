```bash
useradd vol0usr
smbpasswd -a vol0usr

zfs set acltype=posixacl hddtest/vol0
zfs set xattr=sa         hddtest/vol0

setfacl -Rm  u:ajr:rwx,g:ajr:rwx,u:vol0usr:rwx,g:vol0usr:rwx /hddtest/vol0
setfacl -Rdm u:ajr:rwx,g:ajr:rwx,u:vol0usr:rwx,g:vol0usr:rwx /hddtest/vol0
```

`/etc/smb.conf`:
```
[global]
   ...
   map to guest = never
   usershare allow guests = no

[vol0]
   path = /hddtest/vol0
   inherit permissions = yes
   valid users = vol0usr
   read only = no
   hosts allow = 10.90.1.1/24
```