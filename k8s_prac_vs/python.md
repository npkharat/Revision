# Python Scripting – Practical DevOps Scripts

## 1. resource_alert.py

```python
import psutil
import shutil

DISK_LIMIT = 80
CPU_LIMIT = 80
MEM_LIMIT = 80

cpu = psutil.cpu_percent(interval=2)
memory = psutil.virtual_memory().percent
disk = (shutil.disk_usage("/").used / shutil.disk_usage("/").total) * 100

print(f"CPU usage: {cpu}%")
print(f"Memory usage: {memory}%")
print(f"Disk usage: {disk}%")

if cpu > CPU_LIMIT:
    print("Alert: High CPU usage")

if memory > MEMORY_LIMIT:
    print("Alert: High memory usage")

if disk > DISK_LIMIT:
    print("Alert: High Disk usage")

print("Monitoring Completed")
```

## 2. Certificate expiry checker

```python
import ssl
import socket
from datetime import datetime, timezone

domains = ["google.com", "github.com", "example.com"]

for hostname in domains:
    try:
        context = ssl.create_default_context()

        with socket.create_connection((hostname, 443), timeout=10) as sock:
            with context.wrap_socket(sock, server_hostname=hostname) as ssock:
                cert = ssock.getpeercert()

        expiry = datetime.strptime(
            cert["notAfter"], "%b %d %H:%M:%S %Y %Z"
        ).replace(tzinfo=timezone.utc)

        days_left = (expiry - datetime.now(timezone.utc)).days

        if days_left < 0:
            print(f"CRITICAL: {hostname} certificate expired")

        elif days_left < 30:
            print(f"WARNING: {hostname} expires in {days_left} days")

        else:
            print(f"OK: {hostname} - {days_left} days remaining")

    except Exception as e:
        print(f"ERROR: {hostname} - {e}")
```

## 3. cleaning.py

```python
import os
import time

LOG_DIR = "/var/log/myapp"
DAYS = 7

now = time.time()
cutoff = DAYS * 86400

for file in os.listdir(LOG_DIR):
    path = os.path.join(LOG_DIR, file)

    if os.path.isfile(path):
    age = now - os.path.getmtime(path)

    if age > cutoff:
        os.remove(path)
        print("Deleted:", path)

print("Cleanup completed!!!!!")
```

## 4. Backup.py

```python
import os
import tarfile
from datetime import datetime

SOURCE = "/home/ubuntu/app"
BACKUP_DIR = "/home/ubuntu/backups"

os.makedirs(BACKUP_DIR, exist_ok= True)
timestamp = datetime.now().strftime("%Y%m%d_%H%M%S")

backup_file = f"{BACKUP_DIR}/backup_{timestamp}.tar.gz"

with tarfile.open(backup_file, "w:gz") as tar:
    tar.add(SOURCE,arcname="app")

print("Backup Completed:", backup_file)
```

## 5. Email & Slack alert

```python
import smtplib
import socket
from datetime import datetime
from email.message import EmailMessage

import json
import urllib.request

import psutil
import os

CPU_LIMIT = 80
MEM_LIMITS = 80
DISK_LIMIT = 80

cpu = psutil.cpu_percent(interval=2)
memory = psutil.virtual_memory().percent
disk = psutil.disk_usage("/").percent

hostname = socket.gethostname()

message = f"""

Server resource alert

server: {hostname}
time: {datetime.now()}

CPU Usage: {cpu}%
Memory Usage: {memory}%
Disk Usage: {disk}%

"""

alerts = []

if cpu > CPU_LIMIT:
    alerts.append(f"High CPU Usage: {cpu}%")

if memory > MEM_LIMITS:
    alerts.append(f"High Memory Usage: {memory}%")

if disk > DISK_LIMIT:
    alerts.append(f"High Disk Usage: {disk}%")

if alerts:
    message +="\nALERTS\n" + "\n".join(alerts)

    email = EmailMessage()
    email["Subject"] = "Server Resource alerts"
    email["From"] = os.environment["MAIL_SENDER"]
    email["To"] = os.environment["MAIL_TO"]
    email.set_content(message)

    with smtplib.SMTP("smtp.gmail.com", 587) as server:
        server.startls()
        server.login(
            os.environment["MAIL_SENDER"],
            os.environment["MAIL_APP_PASSWORD"]
        )
        server.send_message(email)

    print("Email sent successfully")


    webhook = os.environment.get("SLACK_WEBHOOK")
    if webhook:
        data = json.dump({
            "text": message
        }).encode("utf-8")

        request = urllib.request.Request(
            webhook,
            data=data,
            headers={"Content-Type": "application/json"},
            method= "POST"
        )

        with urllib.request.urlopen(request, timeout=10) as response:
            print("Slack Alert Sent: ", response.status)

else:
    print("Server health Normal")
    print(message)
```