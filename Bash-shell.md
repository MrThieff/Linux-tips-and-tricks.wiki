### How to look how port is open on remote host:
`cat < /dev/tcp/127.0.0.1/22`

### Countdown timer
    #!/bin/bash
    hour=0
    min=10
    sec=0

    while [ $hour -ge 0 ]; do
        while [ $min -ge 0 ]; do
            while [ $sec -ge 0 ]; do
                echo "$hour:$min:$sec\033[0K\r"
                sec=$(($sec-1))
                sleep 1
            done
            sec=59
            min=$(($min-1))
        done
        min=59
        hour=$(($hour-1))
    done
