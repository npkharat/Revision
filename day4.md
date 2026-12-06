# Day 04 — Basic CI/CD Concepts with Jenkins & GitLab

## 1. Jenkinsfile — Basic CI Pipeline

```groovy
pipeline {
    agent any

    stages {
        stage('build') {
            steps {
                echo "Building app.."
            }
        }

        stage('test') {
            steps {
                echo "Testing app.."
            }
        }

        stage('deploy') {
            steps {
                echo "Deplyed app.."
            }
        }
    }
}
```

## 2. GitLab CI/CD — Basic Pipeline

```yaml
stages:
    - build
    - test
    - deploy

git-build:
    stage: build
    script:
        - echo "Building"

app-test:
    stage: test
    script:
        - echo "Testing"

app-deploy:
    stage: deploy
    script:
        - echo "Deployed"
```

## 3. Ansible — Install and Configure Nginx

```yaml
- name: install nginx and configure it
  hosts: all
  become: yes
  tasks:
    - name: install nginx
      yum: 
        name: nginx
        state: present

    - name: configure nginx
      template:
        src: nginx.config.j2
        dest: /etc/nginx/nginx.conf

    - name: start nginx
      service:
        name: nginx
        state: started
        enabled: yes
```

## 4. Terraform — EC2 with Security Group

```hcl
provider "aws" {
    region = "ap-south-1"
}

resource "aws_security_group" "pathnex_sg" {
    name = "pathnex-sg"
    decsription = "Enable ssh and http"

    ingress {
        from_port = 22
        to_port = 22
        protocol = "tcp"
        cidr_blocks = ["0.0.0.0/0"] 
    }

    ingress {
        from_port = 80
        to_port = 80
        protocol = "tcp"
        cidr_block = ["0.0.0.0/0"]
    }

    egress {
        from_port = 0
        to_port = 0
        protocol = "-1"
        cidr_block = ["0.0.0.0/0"]
    }
}
```

## 5. Docker — Apache Container

### Dockerfile

```dockerfile
FROM ubuntu:22.04
RUN apt update && apt install apache2 -y
RUN echo "Hello pathnex" > /var/www/html/index.html
CMD ["apachectl", "-D", "FOREGROUND"]
```