# Day 05 — Advanced CI/CD and Infrastructure Provisioning

## 1. Jenkinsfile — With Git Integration and Testing

```groovy
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', 
                    url: 'github.com'
            }
        }

        stage('Build') {
            steps {
                echo "Building"
            }
        }

        stage('Testing') {
            steps {
                echo "testing"
            }
        }

        stage('Deploy') {
            steps {
                echo "Deploy"
            }
        }
    }
}
```

## 2. GitLab CI/CD — With Docker Build

```yaml
stages:
    - build
    - push
    - deploy

image-build:
    stage: build
    script:
        - docker build -t pathnex-app .

image-push:
    stage: push
    script:
        - docker push pathnex-app

image-deply:
    stage: deploy
    script:
        - kubectl apply -f kubernetes/deployment.yaml
```

## 3. Ansible — Create User and Set Permissions

```yaml
- name: Create new user and set permission
  hosts: all
  become: yes
  tasks:
    - name: create user
      user:
        name: pathnex-user
        state: present
        shell: /bin/bash

    - name: set permission
      file: 
        path: /home/pathnex-user
        owner: pathnex-user
        group: pathnex-user
        mode: '0755'
```

## 4. Terraform — EC2 with Tags and Volume

```hcl
provider "aws" {
    region = "ap-south-1"
}

resource "aws_instance" "pathnexEC2" {
    ami = "ami-xxxxx"
    instance_type = "t2.medium"

    ebs_block_device {
        device_name = "/dev/sdh"
        volume_size = 20
    }
}
```

## 5. Docker — Python Application

### Python Application (`app.py`)

```python
print("Hello from pathnex")
```

### Dockerfile

```dockerfile
FROM python: 3.11
WORKDIR /opt/pathnex/python-app
COPY app.py .
CMD ["python", "app.py"]
```