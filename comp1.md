```
e2fsck -f /dev/ubuntu-vg/ubuntu-lv
lvreduce --resize2fs --size 64GB /dev/ubuntu-vg/ubuntu-lv
lvcreate -L 256GB -n vdata0 ubuntu-vg

apt install vim dialog qemu qemu-kvm libvirt-daemon-system

groupadd -g 500 v
useradd  -u 500 -m v -g v

#usermod -a -G qemu v
usermod -a -G kvm v
usermod -a -G libvirt v
usermod -a -G input v
usermod -a -G v tcadmin

systemctl enable --now libvirtd

blkid /dev/ubuntu-vg/vdata0
echo "UUID=cbed133b-d9f0-4fbb-9928-92ea050dfac4 /vdata0 ext4 defaults,nofail,noatime,norelatime,acl 0 0" | tee -a /etc/fstab
mkdir /vdata0
chown v:v /vdata0
mount /vdata0


chown v:v /vdata0
chmod g+s /vdata0

setfacl -R -b /vdata0
setfacl -R -d -m user:v:rwx,group:v:rwx /vdata0
setfacl -R    -m user:v:rwx,group:v:rwx /vdata0
```

```
virsh pool-destroy default
virsh pool-undefine default

virsh net-destroy default
virsh net-undefine default
```

`/etc/pam.d/common-auth`:
```
...
# here's the fallback if no module succeeds

auth    [default=die]   pam_faillock.so authfail        audit   deny=2 unlock_time=900
auth    sufficient      pam_faillock.so authsucc        audit   deny=2 unlock_time=900

auth    requisite
...
```

`/etc/pam.d/common-account`:
```
...
# end of pam-auth-update config

account required        pam_faillock.so
```

```bash
faillock --user ubuntu
faillock --user ubuntu --reset
```

```bash
tee -a /etc/ssh/sshd_config << EOF
AllowUsers ubuntu
EOF

systemctl restart sshd
```