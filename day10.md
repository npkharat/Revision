# Day 10 — Advanced Kubernetes, Jenkins, and GitLab CI

## 1. Ansible — Create Docker Containers for Multiple Applications

```yaml
- name: Multi-app docker
  host: all
  become: yes
  tasks:
    - name: pull app image
      docker_image:
        name: pathnex-app
        source:  pull

    - name: pull db image
      docker_image:
        name: my-db
        source: pull

    - name: run app container
      docker_container:
        name: web-app-container
        image: pathnex-app
        state: started
        published_ports:
            - "8080:80"

    - name: run db container
      docker_contaier:
        name: db-app-container
        image: my-db
        state: started
        published_ports:
            - "3306:3306"
```

## 2. Terraform — VPC with Private and Public Subnets

```hcl
provider "aws" {
    region = "ap-south-1"
}

resource "aws_vpc" "main" {
    cidr_block = "10.0.0.0/16"
}

resource "aws_subnet" "private_sub" {
    vpc_id = aws_vpc.main.id
    cidr_block = "10.0.1.0/24"
    availablity_zone = "ap-south-1a"
}

resource "aws_subnet" "public_sub" {
    vpc_id = aws_vpc.main.id
    cidr_block = "10.0.2.0/24"
    availibility_zone = "ap-south-1b"
    map_public_ip_on_launch = true
}
```

## 3. Kubernetes — Deploying StatefulSet

```yaml
kind: StatefullSet
apiVersion: apps/v1
metadata:
    name: pathnex-db
spec:
    replicas: 2
    serviceName: "pathnex-db"
    selector:
        matchLabels:
            app: pathnex-db-app
    template:
        metadata:
            labels:
                app: pathnex-db-app
        spec:
            containers:
                - name: db
                  image: mysql:5.7
                  volumeMounts:
                    - name: my-sql-storage
                      mountPath: /var/lib/mysql

    volumeClaimTemplates:
        - metadata:
            name: my-sql-storage
          spec:
            accessModes: ["ReadWriteOnce"]
            resources:
                requests:
                    storage: 1Gi
```

## 4. Jenkinsfile — Build and Deploy to Kubernetes

```groovy
pipeline {
    agent any

    environment {
        IMAGE_NAME = 'pathnex-wbe-app'
    }

    stages {
        stage('build') {
            steps {
                script {
                    docker.build("${env.IMAGE_NAME}")
                }
            }
        }

        stage('push') {
            steps {
                script {
                    docker.withRegistry('https://docker.io', 'docker-cred') {
                        docker.image("${env.IMAGE_NAME"}).push('latest')
                    }
                }
            }
        }

        stage('Deploy') {
            steps {
                script {
                    sh'''
                        kubectl apply -f deployment.yaml
                    '''
                }
            }
        }
    }
}
```

## 5. GitLab CI/CD — Build, Push, and Deploy

```yaml
stages:
    - build
    - push
    - deploy

image-build:
    stage: build
    script:
        - docker build -t pathnex-web-app .

image-push:
    stage: push
    script:
        - docker login -u $USER -p $PASS
        - docker push pathnex-web-app

k8s-deploy:
    stage: deploy
    script:
        - kubectl apply -f deployment.yaml
```

## 6. Docker — Working Directory and COPY

### Dockerfile

```dockerfile
FROM ubuntu:22.04
WORKDIR /opt/pathnex/devops-project
COPY . .
CMD ["ls", "-l", "."]
```