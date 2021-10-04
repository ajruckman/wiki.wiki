References:
- https://docs.citrix.com/en-us/linux-virtual-delivery-agent/current-release/installation-overview/ubuntu.html
- https://www.reddit.com/r/linuxadmin/comments/aixh0u/joining_ubuntu_server_to_windows_ad/eerjend?utm_source=share&utm_medium=web2x
- https://docs.vmware.com/en/VMware-Horizon-7/7.7/linux-desktops-setup/GUID-66FC1A47-616D-4240-A874-2FA07F0C6EF2.html
- https://community.spiceworks.com/topic/2217029-join-ubuntu-18-04-2-to-windows-domain?page=1#entry-8426547
- https://wiki.ubuntuusers.de/Howto/Domain_join_%28Windows_Active_Directory%29_mit_PBIS_Open_Edition/

```bash
wget https://github.com/BeyondTrust/pbis-open/releases/download/9.0.2/pbis-open-9.0.2.534.linux.x86_64.deb.sh
chmod +x pbis-open-9.0.2.534.linux.x86_64.deb.sh
./pbis-open-9.0.2.534.linux.x86_64.deb.sh

sudo domainjoin-cli join hb.ruckman.dev administrator

/opt/pbis/bin/config UserDomainPrefix hb.ruckman.dev
/opt/pbis/bin/config AssumeDefaultDomain true
/opt/pbis/bin/config HomeDirTemplate %H/%D/%U
/opt/pbis/bin/config LoginShellTemplate /bin/bash
```

`visudo`:
```
%domain\ admins ALL=(ALL:ALL) ALL
```

`reboot`



