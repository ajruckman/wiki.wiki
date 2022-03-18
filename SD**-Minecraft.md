```bash
sudo parted /dev/sdx mklabel gpt
sudo parted -a opt /dev/sdx mkpart primary ext4 0% 100%
sudo mkfs.ext4 -L data1 /dev/sdx1

echo "LABEL=data1	/data1	ext4	defaults,noatime	0 2" | sudo tee -a /etc/fstab
sudo mkdir /data1
sudo mount /data1
```

```bash
sudo apt update
sudo apt install vmtouch vnstat
```

```bash
sudo mkdir /data1/mc1
sudo chown sdpnusr:sdpnusr /data1/mc1

mkdir /data1/mc1/lower
mkdir /data1/mc1/work
mkdir /data1/mc1/upper
mkdir /data1/mc1/mnt

tee /data1/mc1/ov-mount.sh << EOF
#!/bin/bash
mount -t overlay overlay -o lowerdir=/data1/mc1/lower,upperdir=/data1/mc1/upper,workdir=/data1/mc1/work /data1/mc1/mnt
EOF

tee /data1/mc1/ov-umount.sh << EOF
#!/bin/bash
umount /data1/mc1/mnt || [ $? -eq 1 ]
EOF
```

```bash
cd /data1
sudo wget https://github.com/ibmruntimes/semeru17-binaries/releases/download/jdk-17.0.2%2B8_openj9-0.30.0/ibm-semeru-open-jre_x64_linux_17.0.2_8_openj9-0.30.0.tar.gz
sudo tar zxvf ibm-semeru-open-jre_x64_linux_17.0.2_8_openj9-0.30.0.tar.gz
sudo rm ibm-semeru-open-jre_x64_linux_17.0.2_8_openj9-0.30.0.tar.gz
```

```bash
mkdir /data1/mc1/worlds

tee /data1/mc1/start.sh << 'EOF'
#!/bin/bash

ID=mc1

WORLDS=/data1/$ID/worlds
RUNTIME=/data1/jdk-17.0.2+8-jre/bin/java
HEAP_SIZE=8G
FLAGS="-XX:+UnlockExperimentalVMOptions -XX:+UseShenandoahGC"
CMD="${RUNTIME} -Xms${HEAP_SIZE} -Xmx${HEAP_SIZE} ${FLAGS} -Dcom.mojang.eula.agree=true -jar server.jar --world-container ${WORLDS}"

echo "Server command line: ${CMD}"

vmtouch -dl /data1/$ID/worlds

while true
do
    sudo /data1/$ID/ov-umount.sh
    sudo /data1/$ID/ov-umount.sh
    sudo /data1/$ID/ov-mount.sh

    cd /data1/$ID/mnt
    ${CMD}

    sudo /data1/$ID/ov-umount.sh
    sudo /data1/$ID/ov-umount.sh

    echo "If you want to completely stop the server process now, press Ctrl+C before the time is up!"
    echo "Rebooting in:"
    for i in 5 4 3 2 1
    do
        echo "$i..."
        sleep 1
    done
    echo "Rebooting now!"
done

sudo /data1/$ID/ov-umount.sh
EOF
```

```bash
sudo tee /etc/systemd/system/mc1.service << EOF
[Unit]
Description=Minecraft Server 1

[Service]
WorkingDirectory=/data1/mc1/
User=sdpnusr
Type=forking

ExecStart=/usr/bin/tmux new-session -s mc1 -d '/data1/mc1/start.sh'

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl enable mc1
```

```bash
tee /data1/mc1/attach.sh << EOF
#!/bin/bash
tmux attach-session -t mc1
EOF

tee /data1/mc1/backup.sh << 'EOF'
#!/bin/bash
tar -zcvf "/tmp/mc1-backup-$(date '+%Y-%m-%d')-$(date +%s).tar.gz" /data1/mc1/worlds/
EOF

chmod +x /data1/mc1/*.sh
```

```bash
sudo ufw allow OpenSSH
sudo ufw allow 25565/tcp
sudo ufw allow 19132/udp
sudo ufw enable
```



```
/minecraft:tp ajthemacboy -74 69 -47 270 0
/desti create spawn_from_steveville

/minecraft:tp ajthemacboy -298 70 6 90 0
/desti create steveville_from_spawn

/portal wand
/portal create name:spawn_to_steveville triggerblock:water desti:steveville_from_spawn
/portal create name:steveville_to_spawn triggerblock:nether_portal desti:spawn_from_steveville

/region create steveville_portal_area
```

```
/worldborder center 0 0
/worldborder set 3072
/worldborder set 4608

/chunky center 0 0
/chunky shape square
/chunky radius 1536
/chunky radius 2304
/chunky start
```

```
/minecraft:tp ajthemacboy 2.5 61 -45.5 -90 0
/setspawn newbies

/minecraft:tp ajthemacboy -49.5 63 -36.5 90 0
/setspawn
```

```
/minecraft:kill @e[type=item,nbt={Item:{id:"minecraft:beetroot"},Tags:["item_spawn_market"]}]

/summon item -38.5 70.5 23.5 {Item:{id:"apple",Count:64},PickupDelay:32767,Age:-32768,Tags:["item_spawn_market"]}
/summon item -38.5 70.5 24.5 {Item:{id:"carrot",Count:64},PickupDelay:32767,Age:-32768,Tags:["item_spawn_market"]}
/summon item -38.5 70.5 25.5 {Item:{id:"potato",Count:64},PickupDelay:32767,Age:-32768,Tags:["item_spawn_market"]}
/summon item -38.5 70.5 26.5 {Item:{id:"sweet_berries",Count:64},PickupDelay:32767,Age:-32768,Tags:["item_spawn_market"]}
/summon item -38.5 70.5 27.5 {Item:{id:"glow_berries",Count:64},PickupDelay:32767,Age:-32768,Tags:["item_spawn_market"]}

/summon item -39.5 70.5 28.5 {Item:{id:"porkchop",Count:64},PickupDelay:32767,Age:-32768,Tags:["item_spawn_market"]}
/summon item -40.5 70.5 28.5 {Item:{id:"beef",Count:64},PickupDelay:32767,Age:-32768,Tags:["item_spawn_market"]}
/summon item -41.5 70.5 28.5 {Item:{id:"chicken",Count:64},PickupDelay:32767,Age:-32768,Tags:["item_spawn_market"]}
/summon item -42.5 70.5 28.5 {Item:{id:"rabbit",Count:64},PickupDelay:32767,Age:-32768,Tags:["item_spawn_market"]}
/summon item -43.5 70.5 28.5 {Item:{id:"mutton",Count:64},PickupDelay:32767,Age:-32768,Tags:["item_spawn_market"]}

/summon item -44.5 70.5 23.5 {Item:{id:"mushroom_stew",Count:64},PickupDelay:32767,Age:-32768,Tags:["item_spawn_market"]}
/summon item -44.5 70.5 24.5 {Item:{id:"rabbit_stew",Count:64},PickupDelay:32767,Age:-32768,Tags:["item_spawn_market"]}
/summon item -44.5 70.5 25.5 {Item:{id:"beetroot_soup",Count:64},PickupDelay:32767,Age:-32768,Tags:["item_spawn_market"]}
/summon item -44.5 70.5 26.5 {Item:{id:"bread",Count:64},PickupDelay:32767,Age:-32768,Tags:["item_spawn_market"]}
/summon item -44.5 70.5 27.5 {Item:{id:"dried_kelp",Count:64},PickupDelay:32767,Age:-32768,Tags:["item_spawn_market"]}

/summon item -41.5 70.5 23.5 {Item:{id:"melon_slice",Count:64},PickupDelay:32767,Age:-32768,Tags:["item_spawn_market"]}
/summon item -41.5 70.5 24.5 {Item:{id:"beetroot",Count:64},PickupDelay:32767,Age:-32768,Tags:["item_spawn_market"]}
/summon item -41.5 70.5 25.5 {Item:{id:"chorus_fruit",Count:64},PickupDelay:32767,Age:-32768,Tags:["item_spawn_market"]}
```

```
/summon squid -57 63 24 {Invulnerable:1b,PersistenceRequired:1b}
/summon glow_squid -57 63 24 {Invulnerable:1b,PersistenceRequired:1b}
/summon tropical_fish -52 63 27 {Invulnerable:1b,PersistenceRequired:1b}
/summon pufferfish -50 63 26 {Invulnerable:1b,PersistenceRequired:1b}

```

