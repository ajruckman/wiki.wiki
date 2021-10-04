```yaml
# netplan for 10 GiB NICs on NAS
network:
    version: 2
    ethernets:
        enp2s0f0:
            ....
        ens5f0:
            addresses: [10.11.0.1/24]
            mtu: 9000
        ens6f0:
            addresses: [10.12.0.1/24]
            mtu: 9000
```

```bash
# Allocate two ZFS volumes and witness volume for Failover Clustering

zfs create block1
zfs create block1/hhvirt1
zfs create block1/hhvirt2
zfs create block1/hhvirtcluster1
zfs create -o compression=off -o dedup=off -o volblocksize=32K -V 1T block1/hhvirt1/drive1
zfs create -o compression=off -o dedup=off -o volblocksize=32K -V 1T block1/hhvirt2/drive1
zfs create -o compression=off -o dedup=off -o volblocksize=32K -V 4G block1/hhvirtcluster1/witness

# Configure tgtadm
tgtadm --lld iscsi --mode target --op new --tid=1 --targetname iqn.2018-08.co.ruckman.household:hhnas1.block1.hhvirt1.iscsi1
tgtadm --lld iscsi --mode target --op new --tid=2 --targetname iqn.2018-08.co.ruckman.household:hhnas1.block1.hhvirt2.iscsi1

tgtadm --lld iscsi --mode logicalunit --op new --tid 1 --lun 1 -b /dev/zvol/block1/hhvirt1/iscsi1
tgtadm --lld iscsi --mode logicalunit --op new --tid 2 --lun 1 -b /dev/zvol/block1/hhvirt2/iscsi1

tgtadm --lld iscsi --mode target --op unbind --tid 1 -I 10.11.0.2
tgtadm --lld iscsi --mode target --op bind --tid 2 -I 10.12.0.2

tgtadm --lld iscsi --mode target --op new --tid=1 --targetname iqn.2021-08.co.ruckman.household:hhnas1.block1.hhvirt1.drive1
tgtadm --lld iscsi --mode target --op new --tid=2 --targetname iqn.2021-08.co.ruckman.household:hhnas1.block1.hhvirt2.drive1
tgtadm --lld iscsi --mode target --op new --tid=3 --targetname iqn.2021-08.co.ruckman.household:hhnas1.block1.hhvirtcluster1.witness

tgtadm --lld iscsi --mode logicalunit --op new --tid 1 --lun 1 -b /dev/zvol/block1/hhvirt1/drive1
tgtadm --lld iscsi --mode logicalunit --op new --tid 2 --lun 1 -b /dev/zvol/block1/hhvirt2/drive1
tgtadm --lld iscsi --mode logicalunit --op new --tid 3 --lun 1 -b /dev/zvol/block1/hhvirtcluster1/witness

tgtadm --lld iscsi --mode target --op bind --tid 1 -I 10.11.0.2 -I 10.12.0.2
tgtadm --lld iscsi --mode target --op bind --tid 2 -I 10.11.0.2 -I 10.12.0.2
tgtadm --lld iscsi --mode target --op bind --tid 3 -I 10.11.0.2 -I 10.12.0.2

# Persist config
tgt-admin --dump > /etc/tgt/targets.conf
```

```powershell
# Set up iSCSI client on Hyper-V Server Core

Set-Service -Name msiscsi -StartupType Automatic
Start-Service msiscsi

New-IscsiTargetPortal -TargetPortalAddress 10.1.0.1
New-IscsiTargetPortal -TargetPortalAddress 10.2.0.1

# Connect to all targets
Get-IscsiTarget | Connect-IscsiTarget -IsPersistent $true

# Mount drives and format
Get-Disk
Initialize-Disk -PartitionStyle GPT -Number 100
New-Partition -DiskNumber 100 -DriveLetter J -UseMaximumSize
Format-Volume -FileSystem NTFS -NewFileSystemLabel hhnas1.block1.hhvirt1.drive1 -DriveLetter J
Format-Volume -FileSystem NTFS -NewFileSystemLabel hhnas1.block1.hhvirt2.drive1 -DriveLetter J

Format-Volume -FileSystem NTFS -NewFileSystemLabel hhnas1.block1.hhvirtcluster1.witness ​-DriveLetter W

# Set MTU
Get-NetAdapterAdvancedProperty -ifAlias "Ethernet ABC"
Set-NetAdapterAdvancedProperty -Name "Ethernet ABC" -DisplayName "Jumbo Packet" -RegistryValue 9014

# View MTU settings
netsh interface ipv4 show subinterfaces
```

```powershell
# Cleanup all targets and reconnect
Get-IscsiTarget | Disconnect-IscsiTarget
Get-IscsiTargetPortal | Remove-IscsiTargetPortal
iscsicli listpersistenttargets
iscsicli removepersistenttarget ROOT\ISCSIPRT\0000_0 iqn.2021-08.co.ruckman.household:hhnas1.block1.hhvirt1.drive1 * 10.11.0.1 3260
iscsicli removepersistenttarget ROOT\ISCSIPRT\0000_0 iqn.2021-08.co.ruckman.household:hhnas1.block1.hhvirt2.drive1 * 10.12.0.1 3260
iscsicli removepersistenttarget ROOT\ISCSIPRT\0000_0 iqn.2021-08.co.ruckman.household:hhnas1.block1.hhvirtcluster1.witness * 10.11.0.1 3260
iscsicli removepersistenttarget ROOT\ISCSIPRT\0000_0 iqn.2021-08.co.ruckman.household:hhnas1.block1.hhvirtcluster1.witness * 10.12.0.1 3260

iscsicli listtargets t
iscsicli listpersistenttargets

# If not automatically reconnected...
iscsicli qlogintarget iqn.2021-08.co.ruckman.household:hhnas1.block1.hhvirt1.drive1
iscsicli qlogintarget iqn.2021-08.co.ruckman.household:hhnas1.block1.hhvirt2.drive1
iscsicli qlogintarget iqn.2021-08.co.ruckman.household:hhnas1.block1.hhvirtcluster1.witness

Update-IscsiTarget
New-IscsiTargetPortal -TargetPortalAddress 10.11.0.1
New-IscsiTargetPortal -TargetPortalAddress 10.12.0.1

Get-IscsiTarget | Connect-IscsiTarget -IsPersistent $true
```

```bash
# /etc/sysctl.conf settings for performance

net.ipv4.tcp_timestamps = 0
net.ipv4.tcp_sack = 0
net.ipv4.tcp_low_latency = 1
net.ipv4.tcp_window_scaling = 0
net.ipv4.tcp_dsack = 0
net.ipv4.tcp_tw_reuse = 1
net.core.netdev_max_backlog = 262144

net.ipv4.tcp_rmem = 4096 87380 16777216
net.ipv4.tcp_wmem = 4096 65536 16777216

--- https://www.cyberciti.biz/faq/linux-tcp-tuning/
net.core.rmem_max = 16777216
net.core.wmem_max = 16777216
net.core.rmem_default = 16777216
net.core.wmem_default = 16777216
net.ipv4.tcp_rmem = 4096 87380 16777216
net.ipv4.tcp_wmem = 4096 87380 16777216
net.ipv4.tcp_mem = 4096 87380 16777216

```