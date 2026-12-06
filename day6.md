# Day 06 — Introduction to CloudFormation and Kubernetes Advanced Concepts

## 1. Ansible — Install Docker

```yaml
- name: install docker
  hosts: all
  become: yes
  tasks:
    - name: install docker
      yum:
        name: docker
        state: present

    - name: enable docker
      service:
        name: docker
        state: started
        enabled: yes
```

## 2. Terraform — Provisioning EC2 with VPC

```hcl
resource "aws_vpc" "main" {
    cidr_block = "10.0.0.0/16"
}

resource "aws_instance" "pathnexEC2" {
    ami = "ami-xxxxxxxxxxx"
    instance_type = "t2.medium"
    subnet_id = aws_subnet.pathnex_sub.id
}
```

## 3. Kubernetes — Pod with Volume Mount

```yaml
kind: Pod
apiVersion: v1
metadata:
    name: pathnex-app
spec:
    containers:
        - name: web
          image: nginx
          volumeMounts:
            - name: html-volume
              mountPath: /usr/share/nginx/html
    volumes:
        - name: html-volume
          hostPath:
            path: /data
            type: DirectoryOrCreate
```

## 4. Shell Script — Check for Running Services

```bash
#!/bin/bash
services = ("nginx" "docker" "httpd")
for service in "${services[@]}"
do
    if systemctl is-active --quite $service; then
        echo "$(service) is running"
    else
        echo "$(service) is not running"
done
```

## 5. Docker — Node.js Application

### JavaScript Application (`app.js`)

```javascript
console.log("Hello from pathnex")
```

### Dockerfile

```dockerfile
FROM node:22-alpine
WORKDIR /opt/pathnex/node-app
COPY app.js .
CMD ["node", "app.js"]
```