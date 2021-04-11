# Host setup

## Enable passwordless `sudo`

`visudo`:  
\> Uncomment `%wheel ...`


## Add yourself to the `wheel` group
```bash
usermod -a -G wheel ajr
```

## Install VFIO packages, `htop`, `pulseaudio`, `libhugetlbfs`, and `nbd`

```bash
transactional-update pkg in libvirt libvirt-client libvirt-daemon qemu qemu-kvm qemu-ovmf-x86_64 qemu-tools qemu-audio-pa htop pulseaudio libhugetlbfs nbd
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

```bash



tee /etc/systemd/system/v-pulseaudio.service << END
[Unit]
Description=PulseAudio system server

[Service]
Type=notify
User=v
Group=v
ExecStart=pulseaudio --daemonize=no --system --realtime --log-target=journal

[Install]
WantedBy=multi-user.target
END


NOT THIS

tee /etc/systemd/system/v-pulseaudio.service << END
[Unit]
Description=Pulseaudio Sound Service for v
Requires=v-pulseaudio.socket

[Service]
Type=notify
User=v
Group=v
ExecStart=/usr/bin/pulseaudio --verbose --daemonize=no
ExecStartPost=/usr/bin/pactl load-module module-alsa-sink
Restart=on-failure

[Install]
Also=v-pulseaudio.socket
WantedBy=default.target
END

tee /etc/systemd/system/v-pulseaudio.socket << END
[Unit]
Description=Pulseaudio Sound System for v

[Socket]
SocketUser=v
SocketGroup=v
Priority=6
Backlog=5
ListenStream=%t/pulse/native

[Install]
WantedBy=sockets.target
END
```

```bash
su - v -c "\
systemctl --user daemon-reload;             \
systemctl --user enable pulseaudio.service; \
systemctl --user enable pulseaudio.socket;  \
systemctl --user start pulseaudio.service   \
"
```

## Networking

### Set these NICs to DHCP
```bash
tee /etc/sysconfig/network/ifcfg-enp2s0 << END
BOOTPROTO='dhcp'
STARTMODE='auto'
END
```
```bash
tee /etc/sysconfig/network/ifcfg-enp6s0 << END
BOOTPROTO='dhcp'
STARTMODE='auto'
END
```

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

`/etc/default/grub`:  
\> `GRUB_TIMEOUT=1`  
\> Add the following to `GRUB_CMDLINE_LINUX_DEFAULT`:  
* `video=efifb:off` - don't use the EFI framebuffer during boot; let VFIO take over the GPU
* `rd.driver.pre=vfio-pci` - load this module early (?)
* `amd_iommu=on iommu=pt` - enable IOMMU; apparently you need both of these
* `systemd.unified_cgroup_hierarchy=1` - force-enable cgroups v2; this allows using `systemd`'s `AllowedCPUs` directive for core isolation
* `transparent_hugepage=never` - disables some functions to make managing hugepages easier; we want to manage them ourselves
* `hugepagesz=2M hugepages=15360` - allocate 15360 2MB hugepages, totaling 30 GBs
* `vfio-pci.ids=10de:1c03,10de:10f1` - give devices with these device IDs to the VFIO driver; usually only necessary for GPUs, as other devices can be taken over at runtime

_Options in `GRUB_CMDLINE_LINUX_DEFAULT` are not applied in recovery mode, meaning you can recover your system without VFIO stealing your GPUs._

_"On Linux hosts, transparent huge pages are huge pages that are automatically provisioned based on process requests. Transparent huge pages are provisioned on a best effort basis, attempting to provision 2 MB huge pages if available but falling back to 4 kB small pages if not. However, no upfront configuration is necessary." Source: https://docs.openstack.org/nova/pike/admin/huge-pages.html_

### Ensure that our hugepages are always reserved
```bash
echo "vm.nr_hugepages=15360" >> /etc/sysctl.conf
```

***

## Finalize changes

```bash
transactional-update initrd
transactional-update --continue grub.cfg
```

\> `reboot`

***

`/etc/pulse/default.pa`:
```bash
load-module module-native-protocol-unix auth-group=v socket=/tmp/pulse-socket
```

```bash
echo exit-idle-time=-1 | tee -a /etc/pulse/daemon.conf
```

```bash
echo default-server = unix:/tmp/pulse-socket | tee -a /etc/pulse/client.conf
echo autospawn = no | tee -a /etc/pulse/client.conf
```

```bash
tee /etc/systemd/system/v-pulseaudio.service << END
[Unit]
Description=PulseAudio sound server for v

[Service]
User=v
ExecStart=/usr/bin/pulseaudio
Restart=on-failure

[Install]
WantedBy=sound.target
END

systemctl enable v-pulseaudio.service
systemctl start  v-pulseaudio.service
```

```
usermod -a -G audio v
pacmd list-sinks
pactl -- set-sink-volume 0 50%
pactl set-sink-mute 0 0
```


```xml
    <qemu:commandline>
        <qemu:arg value="-device"/>
        <qemu:arg value="ich9-intel-hda,bus=pcie.0,addr=0xa0"/> <!-- Change 0xa0 to 0xa1, 2, etc. for other VMs -->
        <qemu:arg value="-device"/>
        <qemu:arg value="hda-micro,audiodev=hda"/>
        <qemu:arg value="-audiodev"/>
        <qemu:arg value="pa,id=hda,server=unix:/tmp/pulse-socket"/>
    </qemu:commandline>
```

***

```bash
printf "f\t/dev/shm/looking-glass\t0660\tv\tv\t-" | tee /etc/tmpfiles.d/looking-glass.conf
```

In Linux guest:
```bash
cd LookingGlass/module
make
sudo dkms install .
sudo modprobe kvmfr
```

Automatic permissions for `/dev/kvmfr0`:
```bash
printf 'SUBSYSTEM=="kvmfr", OWNER="ajr", GROUP="ajr", MODE="0660"' | sudo tee /etc/udev/rules.d/99-kvmfr.rules
```

Take ownership ourselves for now: `sudo chown ajr:ajr /dev/kvmfr0`

```bash
firewall-cmd --permanent --zone=libvirt --add-rich-rule='rule family="ipv4" source address="10.90.1.0/24" port port="5900" protocol="tcp" accept'
firewall-cmd --reload
```

```bash
looking-glass-client win:autoResize=yes win:dontUpscale=yes win:shrinkOnUpscale=yes win:showFPS=yes input:autoCapture=yes -c 10.90.1.1 -f /dev/kvmfr0
```