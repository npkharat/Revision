# Day 08 — Introduction to Docker and CI/CD Pipelines

## 1. Ansible — Install Docker Compose

```yaml
- name: install docker compose
  hosts: all
  become: yes
  tasks:
    - name: install dependencies
      yum:
        name: "python3-pip"
        state: present

    - name: install docker compose
      pip:
        name: docker-compose
```

## 2. Terraform — EC2 with Security Group and EBS Volume

```hcl
provider "aws" {
    region = "ap-south-1"
}

resource "aws_security_group" "pathnex-sg" {
    name = "pathnex-sg"
    description = "enable ssh and http"

    ingress {
        from_port = 22
        to_port = 22
        protocol = "tcp"
        cidr_block = ["0.0.0.0/0"]
    }

    ingress {
        from_port = 80
        to_port = 80
        protocol = "-1"
        cidr_block = ["0.0.0.0/0"]
    }

    egress {
        from_port = 0
        to_port = 0
        protocol = "-1"
        cidr_block = ["0.0.0.0/0"]
    }
}

resource "aws_instance" "pathnexEC2" {
    ami = "ami-xxxxx"
    instance_type = "t2.medium"
    security_groups = [aws_security_group.pathnex.sg.name]

    ebs_block_device {
        device_name = "/dev/sdh"
        volume_size = 20
    }
}
```

## 3. Kubernetes — Service with NodePort

```yaml
kind: Service
apiVersion: v1
metadata:
    name: pathnex-service
spec:
    selector:
        app: pathnex-app
    ports:
        - protocol: TCP
          port: 80
          nodePort: 30007
```

## 4. Jenkinsfile — Docker Build and Push

```groovy
pipeline {
    agent any

    stages {
        stage('Build docker image') {
            steps {
                script {
                    docker.build('pathnex-app')
                }
            }
        }

        stage('push') {
            steps {
                script {
                    docker.withRegistry('https://docker.io', 'docker-cred') {
                        docker.image('pathnex-app').push('tag_name')
                    }
                }
            }
        }
    }
}
```

## 5. GitLab CI/CD — Build and Push Docker Image

```yaml
stages:
    - build
    - push

image-build:
    stage: build
    script:
        - docker build -t pathnex-app

image-push:
    stage: push
    script:
        - docker login -u $USERNAME -p $PASSWORD
        - docker push pathnex-app
```

## 6. Docker — Alpine Linux

### Dockerfile

```dockerfile
FROM alpine:latest
WORKDIR /opt/pathnex/alpine-app
CMD ["echo", "Hello pathnex"]
```