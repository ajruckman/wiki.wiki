Get the IDs of the inputs you wish to use with evdev. For example:
```
/dev/input/by-id/usb-Dell_Dell_Wired_Multimedia_Keyboard-event-kbd
/dev/input/by-id/usb-Logitech_G502_HERO_Gaming_Mouse_028E38693731-event-mouse
```

```bash
tee -a /etc/libvirt/qemu.conf << EOF
cgroup_device_acl = [
    "/dev/null", "/dev/full", "/dev/zero",
    "/dev/random", "/dev/urandom",
    "/dev/ptmx", "/dev/kvm",
    "/dev/input/by-id/usb-Dell_Dell_Wired_Multimedia_Keyboard-event-kbd",
    "/dev/input/by-id/usb-Logitech_G502_HERO_Gaming_Mouse_028E38693731-event-mouse"
]
EOF

systemctl restart libvirtd
```

```xml
<input type='mouse' bus='virtio'/>
<input type='keyboard' bus='virtio'/>
```

```xml
<qemu:commandline>
    <qemu:arg value="-object"/>
    <qemu:arg value="input-linux,id=kbd1,evdev=/dev/input/by-id/usb-Dell_Dell_Wired_Multimedia_Keyboard-event-kbd,grab_all=on,repeat=on"/>
    <qemu:arg value="-object"/>
    <qemu:arg value="input-linux,id=mouse1,evdev=/dev/input/by-id/usb-Logitech_G502_HERO_Gaming_Mouse_028E38693731-event-mouse"/>
</qemu:commandline>
```