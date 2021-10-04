Get the IDs of the inputs you wish to use with evdev. For example:
```
/dev/input/by-id/usb-Dell_Dell_Wired_Multimedia_Keyboard-event-kbd
/dev/input/by-id/usb-Logitech_G502_HERO_Gaming_Mouse_028E38693731-event-mouse
```

Permit input passthrough with SELinux:
```bash
tee -a /etc/libvirt/qemu.conf << EOF
cgroup_device_acl = [
    "/dev/null", "/dev/full", "/dev/zero",
    "/dev/random", "/dev/urandom",
    "/dev/ptmx", "/dev/kvm",
    "/dev/input/by-id/usb-Dell_Dell_Wired_Multimedia_Keyboard-event-if01",
    "/dev/input/by-id/usb-Dell_Dell_Wired_Multimedia_Keyboard-event-kbd",
    "/dev/input/by-id/usb-Dell_Dell_Wired_Multimedia_Keyboard-if01-event-mouse",
    "/dev/input/by-id/usb-Logitech_G502_HERO_Gaming_Mouse_028E38693731-event-if01",
    "/dev/input/by-id/usb-Logitech_G502_HERO_Gaming_Mouse_028E38693731-event-mouse",
    "/dev/input/by-id/usb-Logitech_G502_HERO_Gaming_Mouse_028E38693731-if01-event-kbd"
]
EOF

systemctl restart libvirtd
```

```xml
<input type='mouse' bus='virtio'/>
<input type='keyboard' bus='virtio'/>
```

I'm not sure why other guides say to add `grab_all=on,repeat=on` to the keyboards, things seem fine without those flags for me.

```xml
    <qemu:commandline>
        <qemu:arg value="-object"/>
        <qemu:arg value="input-linux,id=kbd1,evdev=/dev/input/by-id/usb-Dell_Dell_Wired_Multimedia_Keyboard-event-kbd,grab_all=on,repeat=on,grab-toggle=ctrl-ctrl"/>
        <qemu:arg value="-object"/>
        <qemu:arg value="input-linux,id=kbd2,evdev=/dev/input/by-id/usb-Dell_Dell_Wired_Multimedia_Keyboard-event-if01,grab_all=on,repeat=on,grab-toggle=ctrl-ctrl"/>

        <qemu:arg value="-object"/>
        <qemu:arg value="input-linux,id=mouse1,evdev=/dev/input/by-id/usb-Logitech_G502_HERO_Gaming_Mouse_028E38693731-event-mouse"/>
        <qemu:arg value="-object"/>
        <qemu:arg value="input-linux,id=mouse2,evdev=/dev/input/by-id/usb-Logitech_G502_HERO_Gaming_Mouse_028E38693731-event-if01"/>
        <qemu:arg value="-object"/>
        <qemu:arg value="input-linux,id=mouse3,evdev=/dev/input/by-id/usb-Logitech_G502_HERO_Gaming_Mouse_028E38693731-if01-event-kbd,grab_all=on,repeat=on"/>
    </qemu:commandline>
```

On second guess, use same args but replace `ctrl-ctrl` toggle keys with `alt-alt`:
```xml
        <qemu:arg value="-object"/>
        <qemu:arg value="input-linux,id=kbd1,evdev=/dev/input/by-id/usb-Dell_Dell_Wired_Multimedia_Keyboard-event-kbd,grab_all=on,repeat=on,grab-toggle=alt-alt"/>
        <qemu:arg value="-object"/>
        <qemu:arg value="input-linux,id=kbd2,evdev=/dev/input/by-id/usb-Dell_Dell_Wired_Multimedia_Keyboard-event-if01,grab_all=on,repeat=on,grab-toggle=alt-alt"/>
```