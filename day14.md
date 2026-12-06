# Day 14 — Kubernetes Advanced Concepts & Multi-Environment Deployments

## 1. Ansible — Setup Nginx with Reverse Proxy

```yaml
- name: Setup nginx with reverse proxy
  hosts: all
  become: yes
  tasks:
    - name: install nginx
      yum:
        name: nginx
        state: present

    - name: Configure nginx as reverse proxy
      template:
        src: reverse-proxy.conf.j2
        dest: /etc/nginx/conf.d/reverse-procy.conf

    - name: start nginx
      service: 
        name: nginx
        state: started
        enabled: yes
```

## 2. Terraform — Create S3 Bucket with Versioning and Logging

```hcl
provider "aws" {
    region = "ap-south-1"
}

resource "aws_bucket" "pathnex_bucket" {
    bucket = "pathnex-bucket-unique-name"

    versioning = {
        enabled = true
    }

    logging {
        target_bucket = "pathnex-log-bucket"
        target_prefix = "logs/"
    }
}
```

## 3. Kubernetes — Ingress with Nginx Controller

```yaml
kind: Ingress
apiVersion: networking.k8s.io/v1
metadata:
    name: pathnex-ingress
    annotation:
        nginx.ingress.kubernetes.io/rewrite-target: /
spec:
    rules:
        - host: pathnex.local
          http:
            paths:
                - path: /
                  pathType: Prefix
                  backend:
                    service:
                        name: pathnex-service
                        port:
                            number: 80
```

## 4. Jenkinsfile — Build, Test, and Deploy with Stages

```groovy
pipeline {
    agent any

    stages {
        stage('build') {
            steps {
                echo 'Building docker image'
                docker.build('pathnex-web-app')
            }
        }

        stage('Test') {
            steps {
                echo 'Testing'
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                kubectl apply -f deployment.yaml
                '''
            }
        }
    }
}
```

## 5. GitLab CI/CD — Multi-Stage Deployment with Helm

```yaml
stages:
    - build
    - push
    - deploy

build-image: 
    stage: build
    script: 
        - docker build -t pathnex-web-app .

push-image:
    stage: push
    script:
        - docker login -u $USER -p $PASS
        - docker push pathnex-web-app

deploy-to-k8s:
    stage: deploy
    script:
        - helm upgrade --install pathnex-ingress pathnex/nginx-ingress
```

## 6. Docker — CMD vs ENTRYPOINT

### Dockerfile

```dockerfile
FROM ubuntu:22.04
ENTRYPOINT ["echo"]
CMD [""Hello Pathnex"]
```