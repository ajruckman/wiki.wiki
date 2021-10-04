(What the guide doesn't tell you)

```bash
# 1. Install latest dependencies listed on this page: https://openzfs.github.io/openzfs-docs/Developer%20Resources/Building%20ZFS.html

# 2. Clone
git clone https://github.com/openzfs/zfs

# 3. Compile
cd zfs
git checkout master
sh autogen.sh
./configure
make -s -j$(nproc)
make deb

# 4. Install the packages required (many packages are built; not all required)
# Version numbers will change over time; update wildcards as needed
dpkg -i \
    zfs-dkms_2.*_amd64.deb \
    libnvpair3_2.*_amd64.deb \
    libuutil3_2.*_amd64.deb \
    libzfs5_*_amd64.deb \
    libzpool5_*_amd64.deb \
    zfs_2.*_amd64.deb

# 5. Block ZFS from Ubuntu repositories
sudo dpkg --set-selections <<EOF
zfs-dkms hold
EOF

sudo bash -c "cat > /etc/apt/preferences.d/no-ubuntu-zfs.pref" <<EOF
Package: zfsutils-linux
Pin: release *
Pin-Priority: -1
EOF

# 6. Start the minimum necessary services and set them to start at boot
sudo systemctl enable --now zfs-import-cache.service
sudo systemctl enable --now zfs-import-scan.service
sudo systemctl enable --now zfs-import.target
sudo systemctl enable --now zfs-mount.service
sudo systemctl enable --now zfs-share.service
sudo systemctl enable --now zfs-zed.service
sudo systemctl enable --now zfs.target

# 7. Load ZFS kernel module at boot
echo "zfs" > /etc/modules-load.d/zfs.conf

# 8. Create all volumes
zpool create -O atime=off data /dev/nvme0n1

# Allow normal user to create subvolumes
zfs allow ajr mount,create,compression data

# -> As ajr:
zfs create data/bin
zfs create data/code
zfs create data/dock
zfs create data/game
zfs create data/photo
zfs create data/vm
zfs create -o compress=zstd-9 data/comp

zfs set compression=zstd 

# -> As root:
zfs list -H -o name | grep / | xargs -n1 zfs mount
```

