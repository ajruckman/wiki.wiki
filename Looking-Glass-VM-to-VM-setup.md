## Linux guest

Looking Glass kernel module (required for VM-to-VM):
```bash
cd LookingGlass/module
make
sudo dkms install .
sudo modprobe kvmfr
```

Automate permissions for `/dev/kvmfr0`; required for SELinux:
```bash
printf 'SUBSYSTEM=="kvmfr", OWNER="ajr", GROUP="ajr", MODE="0660"' | sudo tee /etc/udev/rules.d/99-kvmfr.rules
```

Take ownership ourselves for now: 
```bash
sudo chown ajr:ajr /dev/kvmfr0
```

## Host
Allow Spice through firewall:
```bash
firewall-cmd --permanent --zone=libvirt --add-rich-rule='rule family="ipv4" source address="10.90.1.0/24" port port="5900" protocol="tcp" accept'
firewall-cmd --reload
```

Automate creation of `/dev/shm/looking-glass`:
```bash
printf "f\t/dev/shm/looking-glass\t0660\tv\tv\t-" | tee /etc/tmpfiles.d/looking-glass.conf
```

Create `/dev/shm/looking-glass` ourselves for now:
```bash
touch /dev/shm/looking-glass && chown v:v /dev/shm/looking-glass && chmod 0660 /dev/shm/looking-glass
```

## Windows guest XML
```xml
<devices>
    <console type="pty"/>
    <channel type="spicevmc">
        <target type="virtio" name="com.redhat.spice.0"/>
    </channel>
    <redirdev bus="usb" type="spicevmc"/>
    <redirdev bus="usb" type="spicevmc"/>
    <input type='mouse' bus='virtio'/>
    <input type='keyboard' bus='virtio'/>

    <!-- [980 VGA] -->
    <hostdev mode='subsystem' type='pci' managed='yes'>
        <driver name='vfio'/>
        <source>
            <address domain='0x0000' bus='0x0b' slot='0x0' function='0x0'/>
        </source>
    </hostdev>
    <!-- [980 HDA] -->
    <hostdev mode='subsystem' type='pci' managed='yes'>
        <driver name='vfio'/>
        <source>
            <address domain='0x0000' bus='0x0b' slot='0x0' function='0x1'/>
        </source>
    </hostdev>

    <shmem name='looking-glass'>
        <model type='ivshmem-plain'/>
        <size unit='M'>128</size>
    </shmem>

    <graphics type="spice" port="5900" autoport="no" listen="0.0.0.0">
        <listen type="address" address="0.0.0.0"/>
        <image compression="off"/>
    </graphics>

    <video>
        <model type='none'/>
    </video>
</devices>
```

## Linux guest XML
```xml
<devices>
    <shmem name='looking-glass'>
        <model type='ivshmem-plain'/>
        <size unit='M'>128</size>
    </shmem>
</devices>
```

## Connect
```bash
looking-glass-client win:autoResize=yes win:dontUpscale=yes win:shrinkOnUpscale=yes win:showFPS=yes input:autoCapture=yes -c 10.90.1.1 -f /dev/kvmfr0
```