# Day 07 — Automating Cloud Infrastructure with Terraform & Ansible

## 1. Ansible — Setup Nginx with Custom Config

```yaml
- name: Setup nginx and custom config
  hosts: all
  become: yes
  tasks:
    - name: Install nginx
      yum:
        name: nginx
        state: present

    - name: Setup nginx
      template:
        src: nginx_config.j2
        dest: /etc/nginx/nginx.conf

    - name: start nginx
      service:
        name: nginx
        state: started
        enabled: yes
```

## 2. Terraform — Provision EC2 with IAM Role

```hcl
provider "aws" {
    region = "ap-south-1"
}

resource "aws_iam_role" "ec2_role" {
    name = "pathnex_ec2_role"

    assume_role_policy = jsonencode({
        Version = "2012-10-17"
        Statement = [
            {
                Action = "sts:AssumeRole"
                Effect = "Allow"
                Principal = {
                    Service = "ec2.amazonaws.com"
                }
            }
        ]
    })
}

resource "aws_instance" "pathnexEC2" {
    ami = "ami-xxxxxxxxxxxxx"
    instance_type = "t2.micro"
    iam_instance_profile = aws_iam_role.ec2_role.name

    tags = {
        Name = "pathnex-ec2"
    }
}
```

## 3. Kubernetes — ConfigMap and Secret Management

### ConfigMap

```yaml
kind: ConfigMap
apiVersion: v1
metadata:
    name: pathnex-config
data:
    app.properties: |
    key = value
```

### Secret

```yaml
---
kind: Secret
apiVersion: v1
metadata:
    name: pathnex-secret
type: opaque
data:
    password: cwi4r23dcekdm
```

## 4. Shell Script — Archive Logs

```bash
#!/bin/bash
tar -czf /var/log/archived_logs.tar.gz /var/log/*.log
```

## 5. Docker — Java Application

### Java Application (`Hello.java`)

```java
class Hello {
    public static void main(String[] args) {
        System.out.println("Hello pathnex");
    }
}
```

### Dockerfile

```dockerfile
FROM alpine/java:17
WORKDIR /opt/pathnex/java-app
COPY Hello.java .
RUN javac Hello.java
CMD ["java", "-cp", ".", "Hello"]
```