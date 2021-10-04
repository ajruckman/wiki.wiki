### Pre-installation

Command to generate secure, random passwords:

```bash
</dev/urandom tr -dc '123456789!@#$%ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz' | head -c16; echo ""
```

Disable SecureBoot in PowerShell:


`Set-VMFirmware -VMName nashost -EnableSecureBoot Off`

---

### Installation

**Source image**: `CentOS-7-x86_64-Minimal-1804.iso`

**IPv4**:

```bash
10.0.0.100
255.255.255.0
10.0.0.1
1.1.1.1, 1.0.0.1
```

**IPv6**: Automatic, DHCP only

**Hostname**: nashost

**Software selection**: minimal install

Do NOT set a password at install - will do over SSH later, after template is saved


**Admin user creation**:
- Full name: "NAS Management"
- Username: "nas"

***Snapshot***

---

### Configuration

Open Hyper-V Console
Login as 'nas'

```bash
sudo su
cd
yum update -y
shutdown now
```

***Snapshot*** - no passwords saved at this point; a clean template

---

Login as nas through Hyper-V Console

Manually type passwords for root and nas users

**Root/user passwords**: see KeeWeb

`shutdown now`

***Snapshot***

---

SSH as nas
```bash
sudo su
cd
rpm --import https://www.elrepo.org/RPM-GPG-KEY-elrepo.org
rpm -Uvh http://www.elrepo.org/elrepo-release-7.0-3.el7.elrepo.noarch.rpm

yum remove kernel-{devel,tools,tools-libs}

yum --enablerepo=elrepo-kernel install kernel-ml kernel-ml-{headers,devel,tools,tools-libs,tools-libs-devel}.x86_64 

grub2-mkconfig -o /boot/grub2/grub.cfg
awk -F\' '$1=="menuentry " {print i++ " : " $2}' /etc/grub2.cfg
grub2-set-default 0
grub2-mkconfig -o /boot/grub2/grub.cfg

reboot
```

SSH as nas
```bash
sudo shutdown now
```

***Snapshot***

---

SSH as nas

This part builds the ZFS kernel modules and is very slow.

```bash
sudo su
cd
yum install epel-release
yum install http://download.zfsonlinux.org/epel/zfs-release.el7_5.noarch.rpm
yum install zfs
shutdown now
```

***Snapshot***

---

SSH as nas
```bash
sudo su
cd
yum install epel-release
yum install http://download.zfsonlinux.org/epel/zfs-release.el7_5.noarch.rpm
yum install zfs

systemctl preset zfs.target zfs-import.target zfs-share.service zfs-mount.service zfs-zed.service zfs-import-cache.service

echo -e "spl\nzfs" > /etc/modules-load.d/zfsonlinux.conf

reboot
```
SSH as nas

```bash
sudo shutdown now
```

***Snapshot***

---

SSH as nas
```bash
sudo su
cd
yum install samba samba-common samba-client -y
mv /etc/samba/smb.conf /etc/samba/smb.conf.bak
shutdown now
```

***Snapshot***

---

In Hyper-V:

* remove old drives from nas
* add new drives to nashost
- disk 0 on scsi location 10
- disk 1 on scsi location 11
* remove DVD drive

Drives are now attached; no more snapshots can be created

---

##### Import pool

SSH as nas
```bash
sudo su
cd
zpool import
zpool import vol -f
--- Update 8/5/2018:
udevadm info -q all -n /dev/sdb, udevadm info -q all -n /dev/sdc
zpool import -d /dev/disk/by-path vol
```

---

### Setup shares

##### Scripts to setup samba config

```bash
cat >/etc/samba/smb.conf <<EOL
[global]
        log file = /var/log/samba/%m
        log level = 2
        map to guest = Bad User
        smb encrypt = Mandatory
EOL
```
```bash
for i in $(find /vol -mindepth 1 -maxdepth 1 -type d -exec basename {} \;); do

cat >>/etc/samba/smb.conf <<EOL
[${i}]
        create mask = 0770
        directory mask = 02770
        force create mode = 0770
        force directory mode = 02770
        path = /vol/${i}
        read only = No
        valid users = @access_${i}
EOL

done
```

---

##### Special setup for a guest share
```bash
[household]
        create mask = 0777
        directory mask = 02777
        force create mode = 0777
        force directory mode = 02777
        path = /vol/household
        read only = No
        guest ok = Yes
```

---

##### Script to create groups
```bash
for i in $(find /vol -mindepth 1 -maxdepth 1 -type d -exec basename {} \;); do
  groupadd access_$i
done
```

---

##### Script to apply permissions. This is slow.

```bash
for i in $(find /vol -mindepth 1 -maxdepth 1 -type d -exec basename {} \; | grep -v "household"); do

	screen -dmS "permissions-$i" bash -c "find /vol/$i -exec chown nobody:access_$i {} \; -exec chmod 02770 {} \;"

done

screen -dmS "permissions-household" bash -c "find /vol/household -exec chown nobody:access_household {} \; -exec chmod 02777 {} \;"
```

---

### More setup

* Disable SELinux in /etc/sysconfig/selinux

```bash
systemctl preset {smb,nmb}
systemctl start {smb,nmb}
systemctl enable {smb,nmb}
```
```bash
firewall-cmd --permanent --add-service=samba
firewall-cmd --reload
```

---

##### Script to add users

```bash
for i in aj backup mediauser safeuser vaultuser appserv0 guest; do
	useradd $i
	echo $i
	smbpasswd -a $i && smbpasswd -e $i
	echo ""
done
```
```bash
gpasswd -M aj,backup access_data
gpasswd -M aj,backup access_backup
gpasswd -M appserv0,aj,backup access_git
gpasswd -M guest,backup access_household
gpasswd -M mediauser access_media
gpasswd -M safeuser,backup access_safe
gpasswd -M vaultuser access_vault
gpasswd -M aj,backup access_lfs
```
---

### Cron + snapshot setup

```bash
yum install -y unzip wget
wget https://github.com/zfsonlinux/zfs-auto-snapshot/archive/master.zip
unzip master.zip
cd zfs-auto-snapshot-master
make install
```
* Remove configs from /etc/cron:
`rm /etc/cron.{d,hourly,daily,weekly,monthly}/zfs-auto-snapshot -f`


* Add all of our snapshot scripts in a single crontab with `crontab -e`:
```bash
0 * * * * /opt/zfsscripts/hourly.sh >> /var/log/zfs-auto-snapshot.log 2>&1
0 0 * * * PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/root/bin /opt/zfsscripts/daily.sh >> /var/log/zfs-auto-snapshot.log 2>&1
0 0 * * 0 PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/root/bin /opt/zfsscripts/weekly.sh >> /var/log/zfs-auto-snapshot.log 2>&1
```

We will keep:

* Snapshots every 1 hour for 1 day
* Snapshots every 1 day for 3 months
* Snapshots every 1 week for 1 year

##### /opt/zfsscripts/hourly.sh:

```bash
#!/bin/bash
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/root/bin
for i in $(find /vol -mindepth 1 -maxdepth 1 -type d -exec basename {} \;); do
	zfs-auto-snapshot --syslog --label=all.hourly --keep=24 vol/$i
done
```

##### /opt/zfsscripts/daily.sh:

```bash
#!/bin/bash
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/root/bin
for i in $(find /vol -mindepth 1 -maxdepth 1 -type d -exec basename {} \;); do
	zfs-auto-snapshot --syslog --label=all.daily --keep=90 vol/$i
done
```
##### /opt/zfsscripts/weekly.sh:
```bash
#!/bin/bash
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/root/bin
for i in $(find /vol -mindepth 1 -maxdepth 1 -type d -exec basename {} \;); do
	zfs-auto-snapshot --syslog --label=all.weekly --keep=52 vol/$i
done
```

---

### VnStat

```
yum install -y vnstat
vnstat --create -i eth0
chown vnstat:vnstat /var/lib/vnstat/eth0
systemctl enable vnstat
systemctl start vnstat
```