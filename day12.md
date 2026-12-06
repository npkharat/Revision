# Day 12 — Scaling Applications and Automation

## 1. Ansible — Setup Auto-Scaling Group (ASG)

```yaml
- name: Setup auto scaling group
  hosts: all
  become: yes
  tasks:
    - name: create launch template
      ec2_asg: 
        name: pathnex-asg
        region: ap-south-1
        launch_config_name: pathnex-launch-config
        min_size: 1
        max_size: 3
        desired_capacity: 2
        vpc_zone_identifier: subnet-xxxxxxx
```

## 2. Terraform — Create a Load Balancer with EC2 Instances

```hcl
provider "aws" {
    region = "ap-south-1"
}

resource "aws_lb" "pathnex-lb" {
    name = "pathnex-lb"
    internal = false
    load_balancer_type = "application"
    security_groups = [aws_security_group.pathnex_alllow_http_https.id]
    subnets = [
        aws_subnet.public_1.id,
        aws_subnet.public_2.id
    ]
}
```

## 3. Kubernetes — Horizontal Pod Autoscaler (HPA) with Load Balancer

### Deployment

```yaml
kind: Deployment
apiVersion: apps/v1
metadata:
    name: pathnex-web-app-deployment
spec:
    replicas: 2
    selector:
        matchLabels:
            app: pathnex-web-app
    template:
        metadata:
            labels:
                app: pathnex-web-app
        spec:
            containers:
                - name: nginx
                  image: nginx
                  ports:
                    - containerPort: 80
```

### Horizontal Pod Autoscaler

```yaml
---
kind: HorizontalPodAutoscaler
apiVersion: autoscaling/v2
metadata:
    name: pathnex-hpa
spec:
    scaleTargetRef:
        name: pathnex-web-app-deployment
        kind: Deployment
        apiVersion: apps/v1
    minReplicas: 5
    maxReplicas: 10
    targetCPUUtilizationPercentage: 80
```

## 4. Jenkinsfile — Implement Parallel Stages

```groovy
pipeline {
    agent any

    stages {
        stage('Build & Test') {
            parallel {
                stage('Build') {
                    steps {
                        git branch: 'main'
                            url: 'https://git.com'
                    }
                }

                stage('Test') {
                    steps {
                        sh'''
                        echo "Running test"
                        '''
                    }
                }
            }
        }

        stage('Deploy') {
            steps {
                sh'''
                echo "Deploying"
                '''
            }
        }
    }
}
```

## 5. GitLab CI/CD — Parallel Jobs for Build & Test

```yaml
stage:
    - build_test
    - deploy

build:
    stage: build_test
    script:
        - docker build -t pathnex-web-app .

test:
    stage: build_test
    script:
        - docker build -t pathnex-web-app .
        - docker run --rm pathnex-web-app npm test

deploy:
    stage: deploy
    script:
        - kubectl apply -d deployment.yaml
```

## 6. Docker — Docker Volumes

### Dockerfile

```dockerfile
FROM ubuntu
VOLUME ["/opt/pathnex/data"]
CMD ["sleep", "3000"]
```

### Create Docker Volume

```bash
docker volume create pathnex-volume
```