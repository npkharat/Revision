# Day 15 — Automation with Terraform, Ansible, and CI/CD Pipelines

## 1. Ansible — Deploy a Web Application to Multiple Hosts

```yaml
- name: Deploy web app to multiple hosts
  hosts: all
  become: yes
  tasks:
    - name: Install apache2
      yum: 
        name: apache2
        state: present

    - name: Copy files
      copy:
        src: /path/to/web/app
        dest: /var/www/html

    - name: start apache
      service: 
        name: apche2
        state: started
        enabled: yes
```

## 2. Terraform — Create EC2 with ALB (Application Load Balancer)

```hcl
provider "aws" {
    region = "ap-south-1"
}

resource "aws_lb" "pathnex_alb" {
    name = "pathnex-lb"
    internal = "false"
    load_balancer_type = "application"
    security_groups = [aws_security_group.pathnex_https.id]
    subnets = [aws_subnet.public.id]
}

resource "aws_instance" "pathnex_ec2" {
    ami = "ami-xxxxxx"
    instance_type = "t2.micro"
    security_groups = [aws_security_group.pathnex_allow_http_from_lb]
    tags = {
        Name = "pathnex-ec2"
    }
}
```

## 3. Kubernetes — Helm Chart for Redis with Persistence

```bash
helm install pathnex-redis bitnami/redis --set persistance.enabled=true --set persistance.size=8Gi
```

## 4. Jenkinsfile — Multi-Environment Deployment

```groovy
pipeline {
    agent any

    environment {
        IMAGE_NAME = 'pathnex-web-app'
        DEPLOY_ENV = 'production'
    }

    stages {
        stage('build') {
            steps {
                script {
                    docker.build('${IMAGE_NAME}')
                }
            }
        }

        stage('test') {
            steps {
                script {
                    echo "testing"
                }
            }
        }

        stage('Deploy') {
            steps {
                script {
                    if (env.DEPLOY_ENV == "production") {
                        sh '''
                        kubectl apply -f kubernetes/prod-deployment.yaml
                        '''
                    }
                    else {
                        sh '''
                        kubectl apply -f kubernetes/dev-deployment.yaml
                        '''
                    }
                }
            }
        }
    }
}
```

## 5. GitLab CI/CD — Environment-Specific Deployments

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
        - echo "testing..."

push-image:
    stage: push
    script:
        - docker login -u $USER -p $PASS

deploy:
    stage: deploy
    script:
        - |
          if [ "$CI_COMMIT_REF_NAME" == 'main' ]; then
            kubectl apply -f kubernetes/prod-deployment.yaml
          else
            kubectl apply -f kubernetes/dev-deployment.yaml
          fi
```

## 6. Docker — Multi RUN Commands

### Dockerfile

```dockerfile
FROM ubuntu
RUN apt update && apt install curl -y && apt install vim -y
CMD ["echo", "Hello Pathnex"]
```