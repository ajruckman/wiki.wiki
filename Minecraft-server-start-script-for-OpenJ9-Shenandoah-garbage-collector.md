Requires `vmtouch` to lock world in virtual memory:
`sudo apt install vmtouch`

```bash
#!/bin/bash
if [ -z "$STY" ]; then exec screen -c /opt/multiscreen.conf -dm -S mc1 /bin/bash "$0"; fi

HEAP_SIZE=4096

JAR_NAME=paper-1.17.1-160.jar
RUNTIME=/opt/jdk-16.0.1+9-jre/bin/java

CMD="${RUNTIME} -Xms${HEAP_SIZE}M -Xmx${HEAP_SIZE}M -XX:+UnlockExperimentalVMOptions -XX:+UseShenandoahGC -jar ${JAR_NAME}"

echo "Server command line: ${CMD}"

vmtouch -dl /opt/mc1/world

while true
do

    pidRunning=$(pgrep -xf '/bin/bash /opt/mc1/start.sh')

    if ! [[ -z "$pidRunning" ]]; then
        if ! [ "$pidRunning" = $$ ]; then
            echo "Another instance of this script is already running. Exiting..."
            echo $pidRunning

            logger Another instance of this script is already running. Exiting...
            logger $pidRunning

            exit 1
        fi
    fi

    cd /opt/mc1
    ${CMD}

    echo "If you want to completely stop the server process now, press Ctrl+C before the time is up!"
    echo "Rebooting in:"
    for i in 5 4 3 2 1
    do
        echo "$i..."
        sleep 1
    done
    echo "Rebooting now!"
done
```