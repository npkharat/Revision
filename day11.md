# Day 11 — Kubernetes with Helm, Advanced Terraform and GitLab CI/CD

## 1. Ansible — Install Helm on Server

```yaml
- name: Install helm 
  hosts: all
  become: true
  tasks:    
    - name: download helm
      get_url:
        url: https://get.helm.sh/helm-v3.7.0-linux-amd64.tar.gz
        dest: /tmp/helm.tar.gz

    - name: Extract helm
      unarchive:
        src: /tmp/helm.tar.gz
        dest: /usr/local/bin/
        remote_src: yes

    - name: set helm permission
      file: 
        path: /usr/local/bin/helm
        mode: '0755'
```

## 2. Terraform — Provision EC2 with Elastic IP

```hcl
resource "aws_eip" "pathnex_eip" {
    instance = aws_instance.pathnex_ec2.id
}

resource "aws_instance" "pathnex_ec2" {
    ami = "ami-xxxxxxx"
    instance_type = "t2.micro"

    tags = {
        Name = "Pathnex-ec2"
    }
}
```

## 3. Kubernetes — Helm Chart for Nginx

```bash
helm repo add stable https://charts.helm.sh/stable
help repo update
helm install pathnex-nginx stable/nginx-ingress
```

## 4. Jenkinsfile — Multi-Stage Pipeline

```groovy
pipeline {
    agent any

    environment {
        IMAGE_NAME = 'pathnex-web-app'
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/pathnex/sample-repo.git'
            }
        }

        stage('build') {
            steps {
                script {
                    docker.build("${env.IMAGE_NAME}")
                }
            }
        }

        stage('deploy') {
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

## 5. GitLab CI/CD — Build, Push, and Deploy with Helm

```yaml
stage:
    - build
    - push
    - deploy

build-image:
    stage: build
    script:
        - docker build -t pathnex-web-app

push-image:
    stage: test
    script:
        - docker login -u $USER -p $PASSWORD
        - docker push pathnex-web-app

deploy-k8s:
    stage: deploy
    script: 
        - helm repo add stable https://charts.helm.sh/stable
        - helm repo update
        - helm repo install pathnex-nginx stable/nginx-ingress
        - kubectl apply -f deployment.yaml
```

## 6. Docker — EXPOSE and Port Mapping

### Dockerfile

```dockerfile
FROM nginx
EXPOSE 80
```

### Docker Run Command

```bash
docker run -d -p 80:80 nginx
```