```
ufw allow OpenSSH
ufw enable

hostnamectl set-hostname pcm-c0

apt install -y vnstat docker.io

mkdir /opt/pcmbots/
chown ubuntu:ubuntu /opt/pcmbots/

docker network create --subnet=10.1.0.0/24 dockernet0

docker run --name pcmbots-pg-0 \
    -e POSTGRES_DB=bots \
    -e POSTGRES_USER=postgres \
    -e POSTGRES_PASSWORD=h8hQSJ5dHMJn8ccXPP5STcWM \
    -d \
    --restart unless-stopped \
    --net dockernet0 \
    --ip 10.1.0.10 \
    -v /opt/pcmbots/src/Database/SQL/01_init.sh:/docker-entrypoint-initdb.d/01_init.sh \
    -v /opt/pcmbots/postgres-data:/var/lib/postgresql/data \
    postgres:14

wget https://packages.microsoft.com/config/ubuntu/21.04/packages-microsoft-prod.deb -O packages-microsoft-prod.deb
dpkg -i packages-microsoft-prod.deb
rm packages-microsoft-prod.deb

apt update
apt install -y dotnet-sdk-6.0

echo "dotnet publish /opt/pcmbots/src/ -o /opt/pcmbots/bin/" | tee /opt/pcmbots/build.sh
chmod +x /opt/pcmbots/build.sh

touch /opt/pcmbots/.env
```

```
#!/bin/bash

rsync -vrP \
        --exclude='bin' \
        --exclude='obj' \
        PCMBots.sln \
        Bot.Mayhem \
        Bot.Percy \
        Database \
        Infrastructure \
        pcm-c0:/opt/pcmbots/src/
```