### Log server (collector)

`/etc/rsyslog.d/50-default.conf`:  
Add before "Log by facility.": 

```
$template RemoteHost,"/var/syslog/hosts/%HOSTNAME%/%$YEAR%-%$MONTH%/syslog-%$YEAR%-%$MONTH%-%$DAY%.log"
*.* ?RemoteHost
```

`/etc/rsyslog.conf`:  
Uncomment the following:
```
# provides UDP syslog reception
module(load="imudp")
input(type="imudp" port="514")

# provides TCP syslog reception
module(load="imtcp")
input(type="imtcp" port="514")
```

```bash
mkdir /var/syslog
chmod -R 770 /var/syslog
chgrp -R syslog /var/syslog
```

### Log clients (producers)

`/etc/rsyslog.d/50-default.conf`:  
Add before "Log by facility.":
```
*.* @{This server's IP}:514
```