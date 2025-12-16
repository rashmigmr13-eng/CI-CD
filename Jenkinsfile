pipeline {
    agent any

    environment {
        IMAGE_NAME = "rashmidevops1/ci-cd-app"
    }

    stages {

        stage('Clone Code') {
            steps {
                echo "📥 Cloning the repository"
                git url: "https://github.com/rashmigmr13-eng/CI-CD.git",
                    branch: "main"
            }
        }

        stage('Build Docker Image') {
            steps {
                echo "🐳 Building Docker image"
                sh "docker build -t ${IMAGE_NAME}:latest ."
            }
        }

        stage('Push to Docker Hub') {
            steps {
                echo "📤 Pushing Docker image to Docker Hub"
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerHub',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {
                    sh '''
                        echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin
                        docker push ${IMAGE_NAME}:latest
                    '''
                }
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                echo "🚀 Deploying to Kubernetes"
                withKubeConfig(credentialsId: 'kubernetes') {
                    sh '''
                        echo "📂 Showing files for debug:"
                        ls -l k8s

                        echo "📦 Applying deployment"
                        kubectl apply -f k8s/deployment.yaml

                        echo "🌐 Applying service"
                        kubectl apply -f k8s/service.yaml
                    '''
                }
            }
        }
    }

    post {
        success {
            echo "✅ Kubernetes deployment successful"
        }
        failure {
            echo "❌ Deployment failed, check Jenkins logs"
        }
    }
}
