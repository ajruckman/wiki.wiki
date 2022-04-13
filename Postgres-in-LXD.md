```
user@server:home# lxd init
Would you like to use LXD clustering? (yes/no) [default=no]: 
Do you want to configure a new storage pool? (yes/no) [default=yes]: no
Would you like to connect to a MAAS server? (yes/no) [default=no]: 
Would you like to create a new local network bridge? (yes/no) [default=yes]: no
Would you like to configure LXD to use an existing bridge or host interface? (yes/no) [default=no]: 
Would you like the LXD server to be available over the network? (yes/no) [default=no]: 
Would you like stale cached images to be updated automatically? (yes/no) [default=yes] no
Would you like a YAML "lxd init" preseed to be printed? (yes/no) [default=no]: yes
config:
  images.auto_update_interval: "0"
networks: []
storage_pools: []
profiles:
- config: {}
  description: ""
  devices: {}
  name: default
projects: []
cluster: null
```

```bash
lxc network create net0 --type=bridge ipv4.nat=true ipv4.address=10.90.10.1/24 ipv6.address=none

sudo ufw allow in on net0
sudo ufw route allow in on net0

echo net.ipv6.conf.all.disable_ipv6=1 | tee -a /etc/sysctl.conf
echo net.ipv6.conf.default.disable_ipv6=1 | tee -a /etc/sysctl.conf
sysctl -w net.ipv6.conf.all.disable_ipv6=1
sysctl -w net.ipv6.conf.default.disable_ipv6=1

mkdir -p /opt/cont/pool0
lxc storage create pool0 dir source=/opt/cont/pool0

lxc launch ubuntu:20.04 pg0 -s pool0
lxc network attach net0 pg0 eth0
lxc config device set pg0 eth0 ipv4.address 10.90.10.10
lxc restart pg0

lxc launch images:rockylinux/8 omd0 -s pool0
lxc network attach net0 omd0 eth0
lxc config device set omd0 eth0 ipv4.address 10.90.10.10
lxc restart omd0
```

```bash
lxc exec pg0 -- /bin/bash

echo net.ipv6.conf.all.disable_ipv6=1 | tee -a /etc/sysctl.conf
echo net.ipv6.conf.default.disable_ipv6=1 | tee -a /etc/sysctl.conf
sysctl -w net.ipv6.conf.all.disable_ipv6=1
sysctl -w net.ipv6.conf.default.disable_ipv6=1

sh -c 'echo "deb http://apt.postgresql.org/pub/repos/apt $(lsb_release -cs)-pgdg main" > /etc/apt/sources.list.d/pgdg.list'
wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | apt-key add -
apt update
apt install -y postgresql
```

```bash
echo "listen_addresses = '*'" >> /etc/postgresql/12/main/postgresql.conf
echo "host    all             all             0.0.0.0/0               md5" >> /etc/postgresql/12/main/pg_hba.conf
systemctl restart postgresql
```

```bash
sudo -u postgres psql
create database db0;
create user db0mgr with encrypted password 'replaceme';
grant all on database db0 to db0mgr;
exit

sudo -u postgres psql db0
```

```sql
-- From: https://dba.stackexchange.com/a/117661
--       https://stackoverflow.com/a/28849656/9911189

-- Create users for new schema
CREATE USER wwts_mgr WITH ENCRYPTED PASSWORD 'asdf' INHERIT;
CREATE USER wwts_usr WITH ENCRYPTED PASSWORD '1234' INHERIT;
CREATE USER wwts_ro  WITH ENCRYPTED PASSWORD '!@#$' INHERIT;

GRANT wwts_usr TO wwts_mgr;
GRANT wwts_ro  TO wwts_usr;

GRANT CONNECT ON DATABASE db0 TO wwts_ro; -- others inherit

-- Create new schema
\connect db0

CREATE SCHEMA wwts AUTHORIZATION wwts_mgr;

SET search_path = wwts;

-- These are not inheritable
ALTER ROLE wwts_mgr IN DATABASE db0 SET search_path = wwts;
ALTER ROLE wwts_usr IN DATABASE db0 SET search_path = wwts;
ALTER ROLE wwts_ro  IN DATABASE db0 SET search_path = wwts;

GRANT CREATE ON SCHEMA wwts TO wwts_mgr;
GRANT USAGE  ON SCHEMA wwts TO wwts_ro ; -- wwts_usr inherits

-- Set default privileges
-- -> Read only
ALTER DEFAULT PRIVILEGES FOR ROLE wwts_mgr GRANT SELECT ON TABLES TO wwts_ro;

-- -> Read/write
ALTER DEFAULT PRIVILEGES FOR ROLE wwts_mgr GRANT INSERT, UPDATE, DELETE, TRUNCATE ON TABLES TO wwts_usr;

-- -> Read/write for sequences
ALTER DEFAULT PRIVILEGES FOR ROLE wwts_mgr GRANT USAGE, SELECT, UPDATE ON SEQUENCES TO wwts_usr;
```

```bash
lxc config device add pg0 port5432tcp proxy listen=tcp:0.0.0.0:5432 connect=tcp:127.0.0.1:5432
ufw allow 5432/tcp
```