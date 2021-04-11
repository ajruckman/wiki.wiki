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
su - v
pacmd list-sinks
pactl -- set-sink-volume 0 50%
pactl set-sink-mute 0 0
```

```xml
<qemu:commandline>
    <qemu:arg value="-device"/>
    <qemu:arg value="ich9-intel-hda,bus=pcie.0,addr=0x0a"/> <!-- Change 0x0b to 0x0c, 0x0d, etc. for other VMs -->
    <qemu:arg value="-device"/>
    <qemu:arg value="hda-micro,audiodev=hda"/>
    <qemu:arg value="-audiodev"/>
    <qemu:arg value="pa,id=hda,server=unix:/tmp/pulse-socket"/>
</qemu:commandline>
```