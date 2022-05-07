```
apt install isc-dhcp-server tftpd-hpa


tee /etc/dhcp/dhcpd.conf << EOF
default-lease-time 600;
max-lease-time 7200;

subnet 10.0.0.0 netmask 255.255.255.0 {
 range 10.0.0.100 10.0.0.199;
    option routers 10.0.0.1;
    option domain-name-servers 1.1.1.1, 1.0.0.1;
    #option domain-name "mydomain.example";
}


#allow booting;
#allow bootp;
option arch code 93 = unsigned integer 16;
filename "bootx64.efi";
next-server 10.0.0.5;
#host ubuntu {
#    hardware ethernet dc:a6:32:65:82:c0;
#    filename "bootx64.efi";
#    next-server 10.0.0.5;
#    fixed-address 10.0.0.5;
#}
EOF

tee /etc/default/isc-dhcp-server << EOF
INTERFACESv4="eth0"
INTERFACESv6=""
EOF

systemctl restart isc-dhcp-server


chown -R tftp:tftp /srv/tftp
```


```
tee /etc/netplan/50-cloud-init.yaml << EOF
network:
    ethernets:
        eth0:
            dhcp4: false
            addresses: [10.0.0.5/24]
            gateway4: 10.0.0.1
            optional: false
    version: 2
EOF
netplan apply

apt install dnsmasq

mkdir /srv/tftp

tee /etc/dnsmasq.d/main.conf << EOF
port=0
interface=eth0
bind-interfaces

server=1.1.1.1
server=1.0.0.1

dhcp-range=eth0,10.0.0.100,10.0.0.199,12h
dhcp-option=option:router,10.0.0.1
dhcp-option=option:dns-server,1.1.1.1,1.0.0.1

dhcp-boot=bootx64.efi
tftp-root=/srv/tftp
enable-tftp
EOF





#echo DNSStubListener=no >> /etc/systemd/resolved.conf
#systemctl restart systemd-resolved
systemctl restart dnsmasq




cd /tmp/

wget http://archive.ubuntu.com/ubuntu/dists/jammy/main/signed/shim-amd64/15.4-0ubuntu9/signed.tar.gz
tar x --file=signed.tar.gz 15.4-0ubuntu9/shimx64.efi.signed -O > /srv/tftp/bootx64.efi

apt download grub-common
dpkg-deb --fsys-tarfile grub-common*deb | tar x ./usr/share/grub/unicode.pf2 -O > /srv/tftp/unicode.pf2

wget -O /srv/tftp/grubx64.efi http://archive.ubuntu.com/ubuntu/dists/jammy/main/uefi/grub2-amd64/current/grubx64.efi



wget https://cdimage.ubuntu.com/ubuntu-server/daily-live/current/jammy-live-server-amd64.iso
mkdir /mnt/live-server
mount jammy-live-server-amd64.iso /mnt/live-server
cp /mnt/live-server/casper/{vmlinuz,initrd} /srv/tftp/
umount /mnt/live-server




mkdir /srv/tftp/grub/

tee /srv/tftp/grub/grub.cfg << EOF
set default="0"
set timeout=-1

if loadfont unicode ; then
  set gfxmode=auto
  set locale_dir=$prefix/locale
  set lang=en_US
fi
terminal_output gfxterm

set menu_color_normal=white/black
set menu_color_highlight=black/light-gray
if background_color 44,0,30; then
  clear
fi

function gfxmode {
        set gfxpayload="${1}"
        if [ "${1}" = "keep" ]; then
                set vt_handoff=vt.handoff=7
        else
                set vt_handoff=
        fi
}

set linux_gfx_mode=keep

export linux_gfx_mode

menuentry 'Ubuntu 20.04' {
        gfxmode $linux_gfx_mode
        linux /vmlinux $vt_handoff quiet splash
        initrd /initrd
}
EOF
```