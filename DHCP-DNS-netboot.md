tee /etc/netplan/50-cloud-init.yaml << EOF
network:
    ethernets:
        eth0:
            dhcp4: false
            addresses: [10.0.0.5/24]
            gateway4: 10.0.0.1
            optional: true
    version: 2
EOF
netplan apply

apt install dnsmasq

mkdir /srv/tftp

echo DNSStubListener=no >> /etc/systemd/resolved.conf
systemctl restart systemd-resolved
systemctl start dnsmasq