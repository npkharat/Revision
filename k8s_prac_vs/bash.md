# Linux Shell Scripting – Practical DevOps Scripts

## 1. server_health.sh

```bash
#!/bin/bash

echo "===== SERVER HEALTH CHECK ====="
echo "Data: $(data)"
echo "Hostname: $(hostnamectl)"

echo "-----Disk Usage-----"
df -h

echo "----- CPU Uptime -----"
uptime

echo "----- Memory Usage -----"
free -h

echo "----- TOP cpu processes -----"
ps aux --sort=-%cpu | head 6

echo "===== Check completed ====="
```

## 2. log_cleaner.sh

```bash
#!/bin/bash

LOG_DIR="/var/log"
DAYS=7

echo "Log cleanup started: $(date)"
find "$(LOG_DIR)" -type f -name "*.log" -mtime +$DAYS -delete

echo "Log cleanup completed: $(date)"
```

## 3. backup_automation.sh

```bash
#!/bin/bash

SOURCE="/home/app/data"
DEST=""/backup"

DATE="$(date +%Y%m%d-%H%M%S)"

if [ ! -d $SOURCE ];then
    echo "File path $(SOURCE) not found. Hence please check source"
    exit 1
fi

mkdir -m "$DEST"

tar -czf "$DEST/backup_$DATE.tar.gz" "$SOURCE"

if [ $? -eq 0 ];then
    echo "Back upi completed - $(DATE)"
else
    echo "Back up failed"
    exit 1
fi
```

## 4. service_monitoring.sh

```bash
#!/bin/bash

SERVICES=("docker" "nginx" "jenkins")

for service in "${SERVICES[@]}"
do
    if [[ $(systemctl is-active "$service") != "active"]]; then
        echo "$service is stopped, Restarting service"
        sudo systemctl restart $service
    fi
done
```