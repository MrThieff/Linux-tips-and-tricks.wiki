### How to look how port is open on remote host:
`cat < /dev/tcp/127.0.0.1/22`

### Kill processes by grep
`kill -kill $(ps -e | grep php | awk '{print $1}')`

### Countdown timer
    #!/bin/bash
    hour=0
    min=10
    sec=0

    while [ $hour -ge 0 ]; do
        while [ $min -ge 0 ]; do
            while [ $sec -ge 0 ]; do
                if [ $(($sec % 5)) -eq 0 ]; then
                    echo "$hour:$min:$sec\033[0K\r"
                fi
                sec=$(($sec-1))
                sleep 1
            done
            sec=59
            min=$(($min-1))
        done
        min=59
        hour=$(($hour-1))
    done

### Get all services
    #centos7
    systemctl list-unit-files
    
    #ubuntu
    service --status-all

### Enable|disable service boot on startup
    #centos7
    systemctl enable sshd.service
    systemctl disable sshd.service
    #ubuntu???
    chkconfig sshd on
    chkconfig sshd off

### Get folders size
    du -sh <file_path>
    du -s * | sort -n -r

### Rename files
    for from in \'op_*.csv\';do
        echo "Original name: ${from}";
        to=${from#"'"}
        to=${to%"'"}
        mv $from $to;
        echo "Renamed to: ${to}";
    done

### Look at the console for the service
    journalctl -f -u logstash -n 100

### Archiving
    tar -czf arch.tar.gz ./* --exclude-vcs --exclude "./node_modules" --exclude "./tests" --exclude "./package-lock.json"

    tar -mxzf arch.tar.gz -C folder 