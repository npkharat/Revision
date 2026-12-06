# Day 20 — Security, Hardening, and Compliance

## 1. Ansible — Configure Firewall with iptables

```yaml
- name: configure firewall with iptables
  hosts: all
  become: yes
  tasks:
    - name: set default policies to drop all traffic 
      command: iptables -P INPUT DROP

    - name: Allow SSH and HTTP traffic
      command: iptables -A INPUT -p tcp --dport 22 -j ACCEPT
      command: iptables -A INPUT -p tcp --dport 80 -j ACCEPT

    - name: Save iptables configuration
      command: service iptables save
```

## 2. Terraform — Configure Security Groups for EC2

```hcl
resource "aws_security_group" "pathnex_sg" {
    name = "pathnex-ec2-sg"
    description = "allow http & ssh"

    ingress {
        from_port = "22"
        to_port = "22"
        protocol = "tcp"
        cidr_block = ["0.0.0.0/0"]
    }

    ingress {
        from_port = "80"
        to_port = "80"
        protocol = "tcp"
        cidr_block = ["0.0.0.0/0"]
    }

    egress {
        from_port = "0"
        to_port = "0"
        protocol = "-1"
        cidr_block = ["0.0.0.0/0"]
    }
}
```

## 3. Kubernetes — RBAC Configuration for Access Control

```yaml
kind: ClusterRoleBinding
apiVersion: rbac.authorization.k8s.io/v1
metadata:
    name: pathnex-cluster-admin
subjects:
    - kind: Group
      name: pathnex-user
      apiGroup: rbac.authorization.k8s.io
roleRef:
    kind: Cluster-admin
    name: cluster-admin
    apiGroup: rbac.authorization.k8s.io
```

## 4. Jenkinsfile — Secure Credentials Management

```groovy
pipeline {
    agent any

    environment {
        REGISTRY_PASSWORD = credentials('docker-registry-password')
    }

    stages {
        stage('Build') {
            steps {
                script {
                    echo "Building docker images..."
                    docker.build('pathnex-web-app')
                }
            }
        }

        stage('test') {
            steps {
                script {
                    echo "Testing..."
                }
            }
        }

        stage('push') {
            steps {
                script {
                    docker.withRegistry('https://docker.io', 'docker-credentials') {
                        docker.image('pathnex-web-app).push('latest')
                    }
                }
            }
        }
    }
}
```

## 5. GitLab CI/CD — Secure Deployment with Secrets Management

```yaml
stages:
    - build
    - push
    - deploy

build:
    stage: build
    script:
        - docker build -t pathnex-web-app .

push:
    stage: push
    script:
        - docker login -u $USER -p $PASSWORD
        - docker push pathnex-web-app

deploy:
    stage: deploy
    script:
        - kubectl apply -f deployment.yaml
        - kubectl get pods --watch
```

## 6. Docker — Docker Networking

```bash
docker network create pathnex-networks

docker run -dit --name c1 --network pathnex-network

docker run -dit --name c2 --name pathnex-network
```