# Day 02 — Services & Tags

## 1. Ansible — Install and Enable Nginx

```yaml
- name: Install nginx and enable it
  hosts: all
  become: yes
  tasks:
    - name: install nginx
      yum:
        name: nginx
        state: present

    - name: enable nginx
      service:
        name: nginx
        state: started
        enabled: yes
```

## 2. Terraform — EC2 with Tags (r5.2xlarge)

```hcl
provider "aws" {
    region = "us-east-1"
}

resource "aws_instance" "pathnexEC2" {
    ami = "ami-xxxxxxxxxxx"
    instance_type = "r5.2xlarge"

    tags = {
        Name        = "pathnex-server"
        Environment = "dev"
        Owner       = "pathnex-student"
    }
}
```

## 3. Kubernetes — Deployment with 2 Replicas

```yaml
kind: Deployment
apiVersion: apps/v1
metadata:
    name: pathnex-app
spec:
    replicas: 2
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
                    - containerPort: 80
```

## 4. Shell Script — Disk Usage

```bash
#!/bin/bash
df -h
```

## 5. Docker — Images and Containers

```bash
docker pull ubuntu
docker images
docker ps -a
```

### Dockerfile

```dockerfile
FROM ubuntu:22.04
RUN apt update
CMD ["echo", "Hello pathnex"]
```