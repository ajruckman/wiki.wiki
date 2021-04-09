`usermod -a -G wheel ajr`

`visudo`:  
\> Uncomment `%wheel ...`


***

## Networking

### Set these NICs to DHCP
```
tee /etc/sysconfig/network/ifcfg-enp2s0 << END
BOOTPROTO='dhcp'
STARTMODE='auto'
END
```
```
tee /etc/sysconfig/network/ifcfg-enp6s0 << END
BOOTPROTO='dhcp'
STARTMODE='auto'
END
```

### Speed up boot by not waiting for DHCP
`vim /etc/sysconfig/network/config`:  
\> Change `WAIT_FOR_INTERFACES` to `1`

***

## Install VFIO packages, `htop`, and `libhugetlbfs`

`transactional-update pkg in libvirt libvirt-client libvirt-daemon qemu qemu-kvm qemu-ovmf-x86_64 qemu-tools htop libhugetlbfs`

`reboot`

***

`/etc/default/grub`:  
\> `GRUB_TIMEOUT=1`  
\> Add the following to `GRUB_CMDLINE_LINUX_DEFAULT`:  
* `video=efifb:off` - don't use the EFI framebuffer during boot; let VFIO take over the GPU
* `rd.driver.pre=vfio-pci` - load this module early (?)
* `amd_iommu=on iommu=pt` - enable IOMMU; apparently you need both of these
* `systemd.unified_cgroup_hierarchy=1` - force-enable cgroups v2; this allows using `systemd`'s `AllowedCPUs` directive for core isolation
* `transparent_hugepage=never` - disabled some functions to make managing hugepages easier; we want to manage them ourselves
* `hugepagesz=2M hugepages=15360` - allocate 15360 2MB hugepages, totaling 30 GBs
* `vfio-pci.ids=10de:1c03,10de:10f1` - give devices with these device IDs to the VFIO driver; usually only necessary for GPUs, as other devices can be taken over at runtime

_Options in `GRUB_CMDLINE_LINUX_DEFAULT` are not applied in recovery mode, meaning you can recover your system without VFIO stealing your GPUs._