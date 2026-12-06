# Day 09 — Docker Integration with Jenkins & GitLab

## 1. Ansible — Setup Docker Container for Nginx

```yaml
- name: Setup docker container for nginx
  hosts: all
  become: yes
  tasks:
    - name: pull nginx image
      docker_image:
        name: nginx
        source: pull

    - name: run container
      docker_container:
        name: nginx-container
        image: nginx
        state: started
        published_ports:
            - "8080:80"
```

## 2. Terraform — EC2 with Auto Scaling Group

```hcl
provider "aws" {
    region = "ap-south-1"
}

resource "aws_launch_configuration" "pathnex_config" {
    name = "pathnex-config"
    image_id = "ami-xxxxxx"
    instance_type = "t2.micro"
}

resource "aws_autoscaling_group" "pathnex_asg" {
    desired_capacity = 2
    min_size = 1
    max_size = 3
    vpc_zone_identifier = ["subnet-xxxxx"]
    launch_configuration = aws_launch_configuration.pathnex_config.id
}
```

## 3. Kubernetes — Horizontal Pod Autoscaler (HPA)

### Deployment

```yaml
kind: Deployment
apiVersion: apps/v1
metadata:
    name: pathnex-deployment
spec:
    replicas: 2
    selectors:
        matchLabels:
            app: pathnex-app
    templates:
        metadata:
            labels:
                app: pathnex-app
        spec:
            containers:
                - name: pathnex-app
                  image: nginx
                  ports:
                    - containerPort: 80
```

### Horizontal Pod Autoscaler

```yaml
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
    name: pathnex-hpa
spec:
    scaleTargetRef:
        apiVersion: apps/v1
        kind: Deployment
        name: pathnex-deployment
    minReplicas: 5
    maxReplicas: 10
    targetCPUUtilizationPercentage: 50
```

## 4. Jenkinsfile — Deploy to Kubernetes

```groovy
pipeline {
    agent any

    stages {
        stage('Deploy to kubernetes') {
            steps {
                sh'''
                kubectl apply -f kubernetes/deployment.yaml
                '''
            }
        }
    }
}
```

## 5. GitLab CI/CD — Deploy to Kubernetes

```yaml
stages:
    - deploy

deploy-to-k8s:
    stage: deploy
    script:
        - kubectl apply -f kubernetes/deployment.yaml
```

## 6. Docker — Environment Variables

### Dockerfile

```dockerfile
FROM ubuntu:22.04
WORKDIR /opt/pathnex/app
ENV INSTITUTE=Pathnex
ENV COURSE=DevOps
CMD ["sh", "-c", "echo \"$INSTITUTE - $COURSE\""]
```