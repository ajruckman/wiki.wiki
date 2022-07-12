# Host setup

### Set hostname
```bash
hostnamectl set-hostname ajr-desktop-h
```

## Add yourself to the `wheel` group
```bash
usermod -a -G wheel ajr
```

## Disable automatic software upgrades and reboots
```bash
systemctl disable --now rebootmgr.service
systemctl disable --now transactional-update.timer
```

## Install VFIO packages, `htop`, `pulseaudio`, `libhugetlbfs`, and `nbd`

```bash
transactional-update pkg in libvirt libvirt-client libvirt-daemon qemu qemu-kvm qemu-ovmf-x86_64 qemu-tools qemu-audio-pa htop pulseaudio libhugetlbfs
```

\> `reboot`

```bash
systemctl enable libvirtd
```

## Add a VM user and prepare your VM folder

```bash
groupadd -g 500 v
useradd  -u 500 -m v

usermod -a -G qemu v
usermod -a -G kvm v
usermod -a -G libvirt v
usermod -a -G input v
usermod -a -G v v
usermod -a -G v ajr

mkdir /opt/vm

chown v:v /opt/vm
chmod g+s /opt/vm

setfacl -R -b /opt/vm
setfacl -R -d -m user:v:rwx,group:v:rwx /opt/vm
setfacl -R    -m user:v:rwx,group:v:rwx /opt/vm
```

```bash
echo user = \"v\" >> /etc/libvirt/qemu.conf
echo group = \"v\" >> /etc/libvirt/qemu.conf
```

## Networking

### Set IP
```bash
tee /etc/sysconfig/network/ifcfg-enp5s0 << END
DEVICE=enp5s0
TYPE=Ethernet
BOOTPROTO=none
ONBOOT=yes
LINK_REQUIRED=no
END

tee /etc/sysconfig/network/ifcfg-enp5s0.103 << END
DEVICE=enp1s0.103
VLAN=yes
ETHERDEVICE=enp5s0
BOOTPROTO=none
ONBOOT=yes
LINK_REQUIRED=no
STARTMODE=auto
IPADDR=10.1.3.157
NETWORK=10.1.3.0
PREFIX=24
END

tee /etc/sysconfig/network/ifcfg-enp5s0.200 << END
DEVICE=enp1s0.200
VLAN=yes
ETHERDEVICE=enp5s0
BOOTPROTO=none
ONBOOT=yes
LINK_REQUIRED=no
STARTMODE=auto
IPADDR=10.2.0.157
NETWORK=10.2.0.0
PREFIX=24
END

rcnetwork restart
```

### Set these NICs to DHCP
#```bash
#tee /etc/sysconfig/network/ifcfg-enp2s0 << END
#BOOTPROTO='dhcp'
#STARTMODE='auto'
#END
#```
#```bash
#tee /etc/sysconfig/network/ifcfg-enp6s0 << END
#BOOTPROTO='dhcp'
#STARTMODE='auto'
#END
#```

### Speed up boot by not waiting for DHCP
`vim /etc/sysconfig/network/config`:  
\> Change `WAIT_FOR_INTERFACES` to `""`

***

# VFIO setup

## VM prep

### Load these modules early with `dracut`

```bash
echo "add_drivers+=\" vfio vfio_iommu_type1 vfio_pci vfio_virqfd \"" | tee /etc/dracut.conf.d/vfio.conf
```

### Set kernel command line flags

Note that although our hypervisor only requires ~0.5 GBs of memory to operate, we can only reserve 2 GBs fewer than the total available memory because of the PCIe memory hole: https://en.wikipedia.org/wiki/PCI_hole 

`/etc/default/grub`:  
\> `GRUB_TIMEOUT=1`  
\> Add the following to `GRUB_CMDLINE_LINUX_DEFAULT`:  
* ~~`video=efifb:off` - don't use the EFI framebuffer during boot; let VFIO take over the GPU~~
* `rd.driver.pre=vfio-pci` - load this module early (?)
* `amd_iommu=on iommu=pt` - enable IOMMU; apparently you need both of these
* `systemd.unified_cgroup_hierarchy=1` - force-enable cgroups v2; this allows using `systemd`'s `AllowedCPUs` directive for core isolation
* `transparent_hugepage=never` - disables some functions to make managing hugepages easier; we want to manage them ourselves
* `hugepagesz=2M hugepages=30720` - allocate 15360 2MB hugepages, totaling 30 GBs
* ~~`vfio-pci.ids=10de:1c03,10de:10f1` - give devices with these device IDs to the VFIO driver; usually only necessary for GPUs, as other devices can be taken over at runtime~~

_Options in `GRUB_CMDLINE_LINUX_DEFAULT` are not applied in recovery mode, meaning you can recover your system without VFIO stealing your GPUs._

_"On Linux hosts, transparent huge pages are huge pages that are automatically provisioned based on process requests. Transparent huge pages are provisioned on a best effort basis, attempting to provision 2 MB huge pages if available but falling back to 4 kB small pages if not. However, no upfront configuration is necessary." Source: https://docs.openstack.org/nova/pike/admin/huge-pages.html_

### Ensure that our hugepages are always reserved
```bash
echo "vm.nr_hugepages=30720" >> /etc/sysctl.conf
```

***

## Finalize changes

```bash
transactional-update initrd
transactional-update --continue grub.cfg
```

\> `reboot`

***



***

