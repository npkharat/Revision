# Day 16 — Advanced CloudFormation & Multi-Region Deployments

## 1. Ansible — Nginx Setup

```yaml
- name: setup nginx
  hosts: all
  become: yes
  vars:
    packages:
        - curl
        - nginx
        - docker
        - vim
        - unzip
        - tree

  tasks:
    - name: install packages 
      yum:
        name: {{packages}}
        state: present
        update_cache: yes
      when: ansible_os_family == "RHEL"

    - name: copy nginx.conf
      copy:
        src: nginx.conf.j2
        dest: /etc/nginx/nginx.conf

    - name: start nginx
      service: 
        name: nginx
        state: started
        enabled: yes
```

## 2. Terraform — Multi-Region VPC with EC2

```hcl
resource "aws_vpc" "main_1_vpc" {
    cidr_block = "10.0.0.0/16"
    region = "us-east-1"
}

resource "aws_vpc" "main_2.vpc" {
    cidr_block = "10.1.0.0/16"
    region = "us-west-1"
}

resource "aws_instance" "pathnex_ec2_east" {
    ami = "ami-xxxxxxxxxxx"
    instance_type = "t2.micro"
    region = "us-east-1"
}

resource "aws_instance" "pathnex_ec2_west" {
    ami = "ami-xxxxxxx"
    instance_type = "t2.micro"
    region = "us-west-1"
}
```

## 3. Kubernetes — Multi-Cluster Deployment with Federation

### Deployment

```yaml
kind: Deployment
apiVersion: apps/v1
metadata:
    name: pathnex-web-app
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
                - name: nginx
                  image: nginx
                  ports:
                    - containerPort: 80
```

### Service

```yaml
---
kind: Service
apiVersion: v1
metadata:
    name: pathnex-service
spec:
    type: ClusterIP
    selector:
        app: pathnex-app
    ports:
        - protocol: TCP
          port: 80
```

## 4. Jenkinsfile — Deploy to Multi-Cluster Environments

```groovy
pipeline {
    agent any

    environment {
        CLUSTER = 'us-east-1'
    }

    stages {
        stage('build') {
            steps {
                echo "Building app"
                docker.build('pathnex-web-app')
            }
        }

        stage('test') {
            steps {
                ehco "Testing app"
            }
        }

        stage('Build') {
            steps {
                script {
                    if (env.CLUSTER == 'us-east-1') {
                        sh 'kubectl --context= us-east-1 apply -f deployment.yaml'
                    }
                    else {
                        sh 'kubectl --context=us-west-1 apply -f deployment.yaml'
                    }
                }
            }
        }
    }
}
```

## 5. GitLab CI/CD — Multi-Region Deployment with Kubernetes

```yaml
stages:
    - build
    - test
    - push
    - deploy

build-image:
    stage: build
    script:
        - docker build -t pathnex-web-app .

test-image:
    stage: test
    script:
        - echo testting

push-image:
    stage: push
    script:
        - docker login -u $USER -p $PASSWORD
        - docker push pathnex-web-app

deploy:
    stage: deploy
    script:
        - |
          if [ "$CI_COMMIT_REF_NAME" == "main" ]; then
            kubectl --context=us-east-1 apply -f kubernetes/prod-deployment.yaml
          else
            kubectl --context=us-west-1 apply -f kubernetes/dev-deployment.yaml
```

## 6. Docker — Shell Script Execution

### start.sh

```bash
#!/bin/bash
echo "Hello Pathnex"
```

### Dockerfile

```dockerfile
FROM ubuntu:22.04
WORDIR /opt/pathnex/scripts
COPY start.sh .
RUN chmod +x start.sh
CMD ["./start.sh"]
```