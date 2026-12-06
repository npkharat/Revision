# Day 17 — Multi-Cloud Deployments, Auto-healing, and Advanced CI/CD

## 1. Ansible — Auto-healing Web Servers with Systemd

```yaml
- name: auto healing web server
  hosts: all
  become: yes
  tasks:
    - name: Start nginx
      service:
        name: nginx
        state: started
        enabled: yes

    - name: auto start nginx
      lineinfile
        path: /etc/systemd/system/nginx.service.d/override.conf
        line: "Restart=always"
        create: yes

    - name: system reload
      command: systemctl daemon-reload
```

## 2. Terraform — Multi-Cloud Infrastructure with AWS and Azure

```hcl
resource "aws_vpc" "main" {
    cidr_block = "10.0.0.0/16"
}

resource "azurerm_virtual_network" "main" {
    name = "pathnex-vnet"
    location = "East-US"
    address_space = ["10.0.0.0/16"]
    resource_group_name = azurerm_resource_group.main.name
}

resource "aws_instance" "pathnex_ec2" {
    ami = "ami-xxxxxxxxxx"
    instance_type = "t2.micro"
    region = "us-east-1"
}

resource "azurerm_linux_virtual_machine" "pathnex_vm" {
    name = "pathnex-virtual-machine"
    resource_group_name = azurerm_resource_group.main.name
    location = "azurerm_resource_group.main.location"
    size = "Standard_B1s"
    admin_username = "azure-user"
    admin_password = "Password@123"
}
```

## 3. Kubernetes — Self-Healing with Liveness and Readiness Probes

```yaml
kind: Deployment
apiVersion: appps/v1
metadata:
    name: pathnex-deployment-app
spec:
    replicas: 3
    selector:
        matechLabels:
            app: pathnex-web-app
    template:
        metadata:
            labels:
                app: pathnex-web-app
        spec:
            containers:
                - name: app
                  imgae: nginx
                  ports:
                    - containerPort: 80
                  livenessProbe: 
                    httpGet:
                        path: /health
                        port: 80
                    initialDelaySeconds: 5
                    periodSeconds: 10
                  readinessProbe:
                    httpGet:
                        path: /health
                        port: 80
                    initialDelaySeconds: 5
                    periodSeconds: 10
```

## 4. Jenkinsfile — Rolling Deployments with Kubernetes

```groovy
pipeline {
    agent any

    environment {
        IMAGE_NAME = 'pathnex-web-app'
    }

    stages {
        stage('Build') {
            steps {
                echo "Building app.."
                docker.build("${env.IMAGE_NAME}")
            }
        }

        stage('test') {
            steps {
                echo "Running test"
            }
        }

        stage('Deploy to k8s') {
            steps {
                script {
                    sh 'kubectl apply -f kubernetes/deployment.yaml'
                    sh 'kubectl rollout status deployment/pathnex-web-app'
                }
            }
        }
    }
}
```

## 5. GitLab CI/CD — Multi-Cloud Deployment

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
        - echo "Testing..."

push:
    stage: push
    script:
        - docker login -u $USER -p $PASSWORD
        - docker push pathnex-web-app

deploy:
    stage: deploy
    script:
        - kubectl --context=aws-cluster apply -f kubernetes/deployment.yaml
        - kubectl --context=azure-cluster apply -f kubernetes/deployment.yaml
```

## 6. Docker — MySQL Container and Data Directory

### Run MySQL Container

```bash
docker run -d --name pathnex-sql -e MYSQL_ROOT_PASSWORD=root mysql:8
```

### Real Path

```text
/var/lib/mysql
```