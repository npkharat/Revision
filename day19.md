# Day 19 — Advanced Monitoring, Logging, and Security

## 1. Ansible — Setup Prometheus for Monitoring

```yaml
- name: setup promethus for monitoring
  hosts: all
  become :yes

  var:
    monitoring_package:
        - prometheus
        - prometheus-node-exporter

  tasks:
    - name: install monitoring stack
      yum:
        name: "{{ monitoring_package }}"
        state: present
        update_cache: yes

    - name: start prometheus
      service:
        name: prometheus
        state: started
        enabled: yes

    - name: start node exporter
      service:
        name: promethus-node-exporter
        state: started
        enabled: yes
```

## 2. Terraform — Setup AWS CloudWatch for Monitoring

```hcl
resource "aws_cloudwatch_log_group" "pathnex_log_group" {
    name = "pathnex-log-group"
}

resource "aws_cloudwatch_log-stream" "pathnex_log_stream" {
    log_group_name = aws_cloudwatch_log_group.pathnex_log_group.name
    name = "pathnex-log-stream"
}
```

## 3. Kubernetes — Deploy Fluentd for Logging

### Fluentd Deployment

```yaml
kind: deployment
apiVersion: apps/v1
metadata:
    name: fluentd
spec:
    replicas: 1
    selector:
        matchLabels:
            app: fluentd
    template:
        metadata:
            labels:
                app: fluentd
        spec:
            container:
                - name: fluentd
                  image: fluent/fluentd
                  ports:    
                    - containerPort: 24224
```

### Fluentd Service

```yaml
---
apiVersion: v1
kind: Service
metadata:
    name: fluentd-service
spec:
    type: ClusterIP
    selector:
        app: fluentd
    ports:
        - protocol: tcp
          port: 24224
```

## 4. Jenkinsfile — Integrating Prometheus Monitoring in Pipeline

```groovy
pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                script {
                    docker.build('pathnex-promethus-app')
                }
            }
        }

        stage('test') {
            steps {
                script {
                    echo "testing..."
                }
            }
        }

        stage('Deploy') {
            steps {
                script {
                    sh 'kubectl apply -f kubernetes/deployment.yaml'
                    sh 'kubectl get pods --watch'
                }
            }
        }
    }
}
```

## 5. GitLab CI/CD — Prometheus and Logging Integration

```yaml
stages: 
    - build
    - test
    - push
    - deploy

build:
    stage: build
    script:
        - docker build -t pathnex-we-app .

test:
    stage: test
    script:
        - docker run pathnex-web-app npm test

push:
    stage: push
    script:
        - docker login -u $USER -p $PASSWORD
        - docker push pathnex-web-app

deploy:
    stage: deploy
    script:
        - kubectl apply -f kubernetes/deployment.yaml
        - kubectl get pods -n app --watch
```

## 6. Docker — Flask Application (Python)

### app.py

```python
from flask import Flask

app = Flask(__name__)

@app.route('/')
def home():
    return "Hello pathnex"

if __name__ == "__main__":
    app.run(host='0.0.0.0', port=5000)
```

### Dockerfile

```dockerfile
FROM python:3.11
WORKDIR /opt/pathnex/python-app
COPY app.py .
RUN pip install flask
CMD ["python", "app.py"]
```