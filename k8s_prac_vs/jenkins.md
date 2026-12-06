# Jenkins – DevSecOps CI/CD Pipeline

## 1. Jenkinsfile – Complete DevSecOps Pipeline

```groovy
pipeline {
    agent {
        label 'docker-agent'
    }


    environment {
        DOCKERHUB_REPO = 'YOUR_DOCKERHUB_USERNAME/my-java-app'
        SONAR_PROJECT_KEY = 'my-java-app'
        GITHUB_URL = 'https://github.com/USERNAME/REPOSITORY.git'
    }

    stages {

        // 1. Git Checkout
        stage('Git Checkout') {
            steps {
                git branch: 'main',
                    credentialsId: 'github-creds',
                    url: env.GITHUB_URL

                sh 'git log -1 --oneline'
            }
        }

        // 2. Maven Build
        stage('Build Application') {
            steps {
                sh '''
                    mvn -B clean package
                '''
            }
        }

        // 3. Semgrep SAST Scan
        stage('Semgrep Security Scan') {
            steps {
                sh '''
                    semgrep scan \
                      --config auto \
                      --severity ERROR \
                      --error \
                      --json \
                      --output semgrep-report.json \
                      .
                '''
            }

            post {
                always {
                    archiveArtifacts(
                        artifacts: 'semgrep-report.json',
                        allowEmptyArchive: true
                    )
                }
            }
        }

        // 4. SonarQube Analysis
        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('sonarqube-prod') {
                    sh '''
                        mvn -B sonar:sonar \
                          -Dsonar.projectKey=$SONAR_PROJECT_KEY
                    '''
                }
            }
        }

        // 5. SonarQube Quality Gate
        stage('SonarQube Quality Gate') {
            steps {
                timeout(time: 10, unit: 'MINUTES') {
                    script {
                        def qualityGate = waitForQualityGate(
                            abortPipeline: true
                        )

                        echo "SonarQube Quality Gate: ${qualityGate.status}"

                        if (qualityGate.status != 'OK') {
                            error "SonarQube Quality Gate FAILED"
                        }
                    }
                }
            }
        }

        // 6. Trivy Filesystem Scan
        stage('Trivy Filesystem Scan') {
            steps {
                sh '''
                    trivy fs \
                      --scanners vuln,misconfig,secret \
                      --severity HIGH,CRITICAL \
                      --exit-code 1 \
                      --format json \
                      --output trivy-fs-report.json \
                      .
                '''
            }

            post {
                always {
                    archiveArtifacts(
                        artifacts: 'trivy-fs-report.json',
                        allowEmptyArchive: true
                    )
                }
            }
        }

        // 7. Docker Image Build
        stage('Docker Build') {
            steps {
                sh '''
                    docker build \
                      -t $DOCKERHUB_REPO:$BUILD_NUMBER \
                      -t $DOCKERHUB_REPO:latest \
                      .
                '''
            }
        }

        // 8. Trivy Docker Image Scan
        stage('Trivy Image Scan') {
            steps {
                sh '''
                    trivy image \
                      --severity HIGH,CRITICAL \
                      --exit-code 1 \
                      --format json \
                      --output trivy-image-report.json \
                      $DOCKERHUB_REPO:$BUILD_NUMBER
                '''
            }

            post {
                always {
                    archiveArtifacts(
                        artifacts: 'trivy-image-report.json',
                        allowEmptyArchive: true
                    )
                }
            }
        }

        // 9. Docker Hub Push
        stage('Push Docker Image') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-creds',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {
                    sh '''
                        set +x

                        echo "$DOCKER_PASS" | docker login \
                          -u "$DOCKER_USER" \
                          --password-stdin

                        docker push $DOCKERHUB_REPO:$BUILD_NUMBER
                        docker push $DOCKERHUB_REPO:latest

                        docker logout
                    '''
                }
            }
        }
    }

    post {
        always {
            archiveArtifacts(
                artifacts: 'target/*.jar',
                allowEmptyArchive: true
            )

            echo 'DevSecOps pipeline execution completed'
        }

        success {
            echo 'SUCCESS: All security gates passed!'
        }

        failure {
            echo 'FAILED: Check Jenkins console output and security reports.'
        }

        cleanup {
            cleanWs()
        }
    }
}
```