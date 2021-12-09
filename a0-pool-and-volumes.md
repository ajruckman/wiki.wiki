```
zpool create -O atime=off -O relatime=off -O ashift=12 a0 mirror \
    /dev/disk/by-id/wwn-0x5000c500dc989883 \
    /dev/disk/by-id/wwn-0x5000c500dca32ea4 \
    /dev/disk/by-id/wwn-0x5000c500dca53f54
```

Bay A: wwn-0x5000c500dc989883
Bay B: wwn-0x5000c500dca32ea4
Bay C: wwn-0x5000c500dca53f54