## Host setup

`/etc/pulse/default.pa`:
```bash
load-module module-native-protocol-unix auth-group=v socket=/tmp/pulse-socket
```

With tips from: https://forum.level1techs.com/t/improving-linux-audio-updated/134511

```bash
tee -a /etc/pulse/daemon.conf << END
exit-idle-time = -1

high-priority = yes
nice-level = -15
realtime-scheduling = yes
realtime-priority = 90

default-sample-format = float32le
default-sample-rate = 44100
alternate-sample-rate = 48000
avoid-resampling = true
resample-method = speex-float-10
END
```

```bash
echo default-server = unix:/tmp/pulse-socket | tee -a /etc/pulse/client.conf
echo autospawn = no | tee -a /etc/pulse/client.conf
```

```bash
printf "v\t-\trtprio\t90\nv\t-\tnice\t-15\n" | tee /etc/security/limits.d/v-pulseaudio.conf
```

```bash
tee /opt/v-pulseaudio-prior.sh << END
#!/bin/bash

for pid in \$\(ps -eLwwo args,lwp \| grep \'\^/usr/bin/pulseaudio\' \| awk \'\{\$2=\$2\}\;1\'  \| cut -d \' \' -f 2\); do
    chrt --fifo 90 $pid
    renice -n -15 $pid
done
END

chmod +x /opt/v-pulseaudio-prior.sh
```

```bash
tee /etc/systemd/system/v-pulseaudio.service << END
[Unit]
Description=PulseAudio sound server for v

[Service]
ExecStart=/usr/bin/su - v -c '/usr/bin/pulseaudio'
Restart=on-failure

[Install]
WantedBy=sound.target
END

tee /etc/systemd/system/v-pulseaudio-prior.service << END
[Unit]
Description=Change the PulseAudio daemon's realtime priority and niceness
After=v-pulseaudio.service
DefaultDependencies=no

[Service]
Type=oneshot
ExecStart=/opt/v-pulseaudio-prior.sh

[Install]
WantedBy=basic.target
END
```

```bash
systemctl enable v-pulseaudio.service
systemctl start  v-pulseaudio.service
systemctl enable v-pulseaudio-prior.service
systemctl start  v-pulseaudio-prior.service
```

```
usermod -a -G audio v
su - v
pacmd list-sinks
pactl set-sink-volume @DEFAULT_SINK@ 50%
pactl set-sink-mute @DEFAULT_SINK@ 0
```

```xml
<qemu:commandline>
    <qemu:arg value="-device"/>
    <qemu:arg value="ich9-intel-hda,bus=pcie.0,addr=0x0a"/> <!-- Change 0x0b to 0x0c, 0x0d, etc. for other VMs -->
    <qemu:arg value="-device"/>
    <qemu:arg value="hda-micro,audiodev=hda"/>
    <qemu:arg value="-audiodev"/>
    <qemu:arg value="pa,id=hda,server=unix:/tmp/pulse-socket,out.mixing-engine=off"/>
</qemu:commandline>
```

## Guest setup

Use the settings in `daemon.conf` on the host in the guest.

```bash
tee -a ~/.config/pulse/daemon.conf << END
high-priority = yes
realtime-scheduling = yes
realtime-priority = 9
nice-level = -11

default-sample-format = float32le
default-sample-rate = 44100
alternate-sample-rate = 48000
avoid-resampling = true
resample-method = speex-float-10
END
```

***

## ~~Unmute and set volume whenever headphones are plugged in~~

### Warning: this breaks media keys in my VMs! Not recommended!

```bash
transactional-update pkg in acpid
reboot
```

```bash
systemctl enable acpid
systemctl start acpid
```

Find the event you want to monitor for by running:
```bash
acpi_listen
```
and plugging in headphones; should be `jack/lineout LINEOUT plug`.

```bash
tee /etc/acpi/events/headphones-plug << END
event=jack/lineout LINEOUT plug
action=/etc/acpi/headphones-plug.sh
END

tee /etc/acpi/headphones-plug.sh << END
#!/bin/bash
su - v << END2
pactl set-sink-volume alsa_output.pci-0000_0d_00.4.analog-stereo 50%
pactl set-sink-mute alsa_output.pci-0000_0d_00.4.analog-stereo 0
END2
END

chmod +x /etc/acpi/headphones-plug.sh

systemctl restart acpid
```