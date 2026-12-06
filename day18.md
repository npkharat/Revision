# Day 18 — High Availability, Multi-Region, and Auto-scaling

## 1. Ansible — Configure HAProxy for Load Balancing

```yaml
- name: configure HA proxy
  hosts: all
  become: yes
  tasks:
    - name: install HAproxy
      yum:
        name: haproxy
        state: present

    - name: configure HAproxy
      template:
        src: haproxy.cfg.j2
        dest: /etc/haproxy/haproxy.cfg

    - name: start HAproxy service
      service:
        name: haproxy
        state: started
        enabled: yes
```

## 2. Terraform — Multi-Region Auto-scaling Group with ALB

```hcl
provider "aws" {}

resource "aws_lb" "pathnex_lb" {
    name = "pathnex-lb"
    internal = false
    load_balncer_type = "Application"
    security_groups = [aws_security_group.pathnex_https_allow.id]
    subnets = [aws.subnet.pathnex_sub_1.id, aws_subnet.pathnex_sub_2.id]
}

resource "aws_instance" "pathnex_ec2" {
    ami = "ami-xxxxxxxxxxxxxxxxxx"
    instance_type = "t2.micro"
    security_groups = [aws_security_group.pathnex_ec2_sg_allow_http_to_lb.id]
}

resource "aws_autoscaling_group" "pathnex_asg" {
    desired_capacity = 3
    min_size = 2
    max_size = 5
    vpc_zone_identifier = [aws_subnet.public.id, aws_subnet.public2.id]
    launch_configuration = aws_launch_configuration.pathnex_config.id
}
```

## 3. Kubernetes — Horizontal Pod Autoscaler with Multiple Replicas

### Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata: 
    name: pathnex-app
spec:
    replicas: 1
    selector:
        matchLabels:
            app: pathnex-app
    template:
        metadata:
            labels:
                app: pathnex-app
        spec:
            containers:
                - name: pathnex
                  image: nginx
                  ports:
                    - containerPort: 90
```

### Horizontal Pod Autoscaler

```yaml
---
apiVersion: autoscaling/v1
kind: HorizontalPodAutoscaler
metadata:
    name: pathnex-hpa
spec:
    scaleTargetRef:
        name: pathnex-app
        kind: Deployment
        apiVersion: apps/v1
    maxReplicas: 2
    minReplicas: 10
    targetCPUUtilizationPercentage: 80
```

## 4. Jenkinsfile — Blue-Green Deployment Strategy

```groovy
pipeline {
    agent any

    stages {
        stage('build') {
            steps {
                script {
                    docker.build("pathnex-web-app")
                }
            }
        }

        stage('test') {
            steps {
                script {
                    echo "running test"
                }
            }
        }

        stage('deploy') {
            steps {
                script {
                    sh 'kubectl apply -f kubernetes/blue-dep.yaml'
                    sh 'kubectl apply -f kubernetes/green-dep.yaml'
                    sh 'kubectl rollout status deployment/blue-deplyment'
                    sh 'kubectl rollout status deployment/green-deployment'
                }
            }
        }
    }
}
```

## 5. GitLab CI/CD — Blue-Green Deployment with Kubernetes

```yaml
stages:
    - build
    - test
    - push
    - deploy

build:
    stage: build
    script: 
        - docker build -t pathnex-web-app .

test:
    stage: test
    script:
        - docker run pathenx-web-app npm test

push:
    stage: push
    script:
        - docker login -u $USER -p $PASSWORD
        - docker push pathnex-web-app

deploy:
    stage: deploy
    script: 
        - kubectl apply -f kubernetes/blue-dep.yaml
        - kubectl apply -f kubernetes/green-dep.yaml
        - kubectl rollout status deployment/blue-deployment
        - kubectl rollout status deployment/green-deployment
```

## 6. Docker — Redis Container

```bash
docker run -d --name pathnex-redis redis
```