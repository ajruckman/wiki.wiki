https://www.ostechnix.com/setup-headless-virtualization-server-using-kvm-ubuntu/

```bash
apt install qemu-kvm libvirt-bin virtinst bridge-utils vnstat nethogs iftop --no-install-recommends

### Delete default bridge
ip link delete virbr0 type bridge
ip link delete virbr0-nic type bridge

### Enable virtio modules
# https://www.linux-kvm.org/page/Using_VirtIO_NIC

vim /etc/initramfs-tools/modules
# Add:
# virtio
# virtio_pci
# virtio_ring
# virtio_net
# virtio_blk

update-initramfs -u

### Setup second SSD
# https://www.ibm.com/support/knowledgecenter/en/SSDV85_4.1.0/Admin/tasks/creatingLVMdeviceonhh.html

pvcreate /dev/sdx
vgcreate kvm01-vg /dev/sdx
lvcreate -L 32G -n pfsense1 kvm01-vg

### Install
# source_mode=bridge required to allow direct connecting host to eno3
# https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/6/html/virtualization_administration_guide/sect-attch-nic-physdev
virt-install \
--debug \
--name pfsense1 \
--memory 16384 \
--cpu host \
--vcpus 8 \
--disk /dev/kvm01-vg/pfsense1 \
--cdrom /var/lib/libvirt/boot/pfSense-CE-2.4.4-RELEASE-p3-amd64.iso \
--os-type unix \
--network type=direct,source=eno2,model=virtio,source_mode=vepa \
--network type=direct,source=eno3,model=virtio,source_mode=bridge \
--graphics vnc,listen=0.0.0.0,port=5999,password=QACaqji8K9NWTtk7

#--network type=direct,source=eno3,source_mode=vepa

# Disable hardware checksum offloading in pfSense for virtio performance
# https://docs.netgate.com/pfsense/en/latest/virtualization/virtio-driver-support.html
 
virsh autostart pfsense1
virsh edit pfsense1

# To stop VMs
# virsh destroy asdf

# To delete VMs
# virsh undefine asdf

### pfSense shell: disable firewall temporarily to access web interface; needs to be done again after initial setup
pfctl -d

### Use time.cloudflare.com for NTP
### Enable logging for default rules
```