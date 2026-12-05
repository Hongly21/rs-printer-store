pipeline {
    agent {
        kubernetes {
            label 'k8s-agent'
        }
    }
    environment {
        DOCKER_IMAGE = "hongly21/nextjs-k8s-app"
    }
    stages {
        stage('1. GitHub Checkout') {
            steps {
                checkout scm
            }
        }
        stage('2. Run Automated Tests') {
            steps {
                container('kubectl') {
                    sh 'echo "Verifying Next.js project files..."'
                    sh 'test -f package.json && test -f Dockerfile && test -f deployment.yaml'
                    sh 'echo "Project structure verified!"'
                }
            }
        }
        stage('3. Build & Push Docker Image') {
            steps {
                container('docker') {
                    withCredentials([usernamePassword(credentialsId: 'Jenkins-CICD', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
                        sh '''
                            echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin
                            docker build -t $DOCKER_IMAGE:${BUILD_NUMBER} -t $DOCKER_IMAGE:latest .
                            docker push $DOCKER_IMAGE:${BUILD_NUMBER}
                            docker push $DOCKER_IMAGE:latest
                        '''
                    }
                }
            }
        }
        stage('4. Deploy to Kubernetes') {
            steps {
                container('kubectl') {
                    sh '''
                        sed -i "s|hongly21/nextjs-k8s-app:latest|$DOCKER_IMAGE:${BUILD_NUMBER}|g" deployment.yaml
                        kubectl apply -f deployment.yaml
                    '''
                }
            }
        }
        stage('5. Verify Rollout') {
            steps {
                container('kubectl') {
                    sh '''
                        kubectl rollout status deployment/nextjs-webapp
                        kubectl get pods,svc
                    '''
                }
            }
        }
    }
}
