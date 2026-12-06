# Day 03 — Ansible, Terraform & Kubernetes Basics

## 1. Ansible — Install Apache and Start Service

```yaml
- name: install apache and start service
  hosts: all
  become: yes
  tasks:
    - name: install apache
      yum:
        name: httpd
        state: present

    - name: start httpd service
      service:
        state: started
        enabled: yes
```

## 2. Terraform — EC2 Instance (t3.medium)

```hcl
provider "aws" {
    region = "ap-south-1"
}

resource "aws_instance" "pathnexEC2" {
    ami = "ami-xxxxxxxxxxx"
    instance_type = "t3.medium"

    tags = {
        Name = "pathnex-ec2"
    }
}
```

## 3. Kubernetes — Create a ReplicaSet with 3 Replicas

```yaml
kind: ReplicaSet
apiVersion: apps/v1
metadata:
    name: pathnex-app
spec:
    replicas: 3
    selector:
        matchLabels:
            app: pathnex-app
    template:
        metadata:
            labels:
                app: pathnex-app
        spec:
            containers:
                - name: app
                  image: nginx
                  ports:
                    containerPort: 80
```

## 4. Shell Script — User Info

```bash
#!/bin/bash
echo "Current user: $(whoami)"
echo "Current user group $(groups)"
```

## 5. Docker — Nginx Web Server

### Dockerfile

```dockerfile
FROM nginx:latest
COPY index.html /usr/share/nginx/html/index.html
```

### Bash Commands

```bash
docker build -t pathnex-nginx .
docker run -d -p 80:80 pathnex-nginx
```