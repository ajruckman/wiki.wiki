```bash
tee /opt/systemd-isolate-cpus.sh << END
#!/bin/bash

sudo systemctl set-property --runtime -- user.slice   AllowedCPUs=0,6
sudo systemctl set-property --runtime -- system.slice AllowedCPUs=0,6
sudo systemctl set-property --runtime -- init.scope   AllowedCPUs=0,6
END

tee /opt/systemd-deisolate-cpus.sh << END
#!/bin/bash

sudo systemctl set-property --runtime -- user.slice   AllowedCPUs=0-11
sudo systemctl set-property --runtime -- system.slice AllowedCPUs=0-11
sudo systemctl set-property --runtime -- init.scope   AllowedCPUs=0-11
END

chmod +x /opt/systemd-isolate-cpus.sh
chmod +x /opt/systemd-deisolate-cpus.sh

tee /etc/systemd/system/isolate-cpus.service << END
[Unit]
Description=Restrict CPUs available to systemd processes
Before=basic.target
After=sysinit.target
DefaultDependencies=no

[Service]
Type=oneshot
ExecStart=/opt/systemd-isolate-cpus.sh

[Install]
WantedBy=basic.target
END

systemctl enable isolate-cpus
systemctl start isolate-cpus
```