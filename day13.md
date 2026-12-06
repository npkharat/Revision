# Day 13 — Advanced Automation with CloudFormation and CI/CD

## 1. Ansible — Multi-Node Nginx Setup

```yaml
- name: Setup multi node nginx setup
  hosts: all
  become: yes
  tasks:
    - name: install nginx
      yum:
        name: nginx
        state: present

    - name: start nginx
      service:
        name: nginx
        state: started
        enabled: yes
```

## 2. Terraform — Create IAM Users and Policies

```hcl
resource "aws_iam_user" "pathnex_user" {
    name = "pathnex_user"
}

resource "aws_iam_policy" "pathnex_policy" {
    name = "pathnex_policy"
    description = "Policy for pathnex application"

    policy = jsonencode(
        {
            Version = "2012-10-17"
            Statement = [
                {
                    Action = "s3:ListBucket"
                    Effect = "Allow"
                    Resource = "arn:aws:s3:::pathnex-bucket/*"
                },
            ]
        }
    )
}
```

## 3. Kubernetes — Deploy Nginx with ConfigMap and Secrets

### ConfigMap

```yaml
kind: ConfigMap
apiVersion: v1
metadata:
    name: pathnex-config
data:
    nginx.conf: |
        server{
            listen 80;
            server_name localhost;
            location / {
                root /usr/share/nginx/html;
                index index.html index.htm;
            }
        }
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
    password: skcndedndnc
```

### Deployment

```yaml
---
apiVersion: apps/v1
kind: Deployment
metadata:
    name: pathnex-nginx-deployment
spec:
    replicas: 2
    selector:
        matchLabels:
            app: pathnex-nginx
    template:
        metadata:
            labels:
                app: pathnex-nginx
        spec:
            containers:
                - name: pathnex-nginx-app
                  image: nginx
                  volumeMounts:
                    - name: nginx-config
                      mountPath: /etc/nginx/nginx.conf
                      subPath: nginx.conf
                      readOnly: true

                    - name: nginx-secret
                      mountPath: /etc/nginx/secret
                      readOnly: true
                  ports:
                    - containerPort: 80
            volumes:
                - name: nginx-config
                  configMap:
                    name: nginx-config

                - name: nginx-secret
                  secret:
                    secretName: nginx-secret
```

## 4. Jenkinsfile — Multi-Branch Pipeline with Docker Build

```groovy
pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                script {
                    docker.build('pathnex-app')
                }
            }
        }

        stage('Deploy') {
            steps {
                script {
                    kubectl apply -f kubernetes/deployment.yaml
                }
            }
        }
    }
}
```

## 5. GitLab CI/CD — Advanced Deployment with Helm

```yaml
stages:
    - build
    - push
    - deploy

build:
    stage: build
    script:
        - docker build -t pathnex-app .

push:
    stage: push
    script: 
        - docker login -u $USERNAME -p $PASSWORD
        - docker push pathnex-app

deploy:
    stage: deploy
    script:
        - helm repo add pathnex https://charts.pathnex.com
        - helm install pathnex-nginx pathnex/nginx-ingress
```

## 6. Docker — COPY vs ADD

### Dockerfile

```dockerfile
FROM ubuntu:22.04
COPY pathnex.file /opt/pathnex/files/
ADD pathnex.tar.gz /opt/pathnex/files/extracted/
```