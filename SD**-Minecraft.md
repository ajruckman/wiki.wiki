```bash
sudo mkdir /opt/mc0
sudo chown sdpnusr:sdpnusr /opt/mc0

mkdir /opt/mc0/lower
mkdir /opt/mc0/work
mkdir /opt/mc0/upper
mkdir /opt/mc0/mnt

tee /opt/mc0/mount.sh << EOF
#!/bin/bash
mount -t overlay overlay -o lowerdir=/opt/mc0/lower,upperdir=/opt/mc0/upper,workdir=/opt/mc0/work /opt/mc0/mnt
EOF

tee /opt/mc0/umount.sh << EOF
#!/bin/bash
umount /opt/mc0/mnt
EOF

chmod +x /opt/mc0/*.sh

cd /opt
sudo wget https://github.com/ibmruntimes/semeru17-binaries/releases/download/jdk-17.0.2%2B8_openj9-0.30.0/ibm-semeru-open-jre_x64_linux_17.0.2_8_openj9-0.30.0.tar.gz
sudo tar zxvf ibm-semeru-open-jre_x64_linux_17.0.2_8_openj9-0.30.0.tar.gz
sudo rm ibm-semeru-open-jre_x64_linux_17.0.2_8_openj9-0.30.0.tar.gz


```



```
/worldborder center 0 0
/worldborder set 3072

/chunky center 0 0
/chunky shape square
/chunky radius 1536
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

