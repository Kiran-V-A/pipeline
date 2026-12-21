
pipeline {
    agent any

    environment {
        REGISTRY = "localhost:5000"
        IMAGE_NAME = "student-demo-app"

        // Python installation path
        PATH+PYTHON = 'C:/Users/avkir/AppData/Local/Python/pythoncore-3.15-64'
    }

    stages {

        stage('1. Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('2. Application Build & Test') {
            steps {
                echo "Checking Python version..."
                bat 'python --version'

                echo "Verifying Python syntax..."
                bat 'python -m py_compile app.py'
            }
        }

        stage('3. Build & Tag Docker Image') {
            steps {
                echo "Building Docker image..."

                bat "docker build -t ${env.REGISTRY}/${env.IMAGE_NAME}:${env.BUILD_NUMBER} -t ${env.REGISTRY}/${env.IMAGE_NAME}:latest ."
            }
        }

        stage('4. Push Image to Registry') {
            steps {
                echo "Pushing Docker images..."

                bat "docker push ${env.REGISTRY}/${env.IMAGE_NAME}:${env.BUILD_NUMBER}"

                bat "docker push ${env.REGISTRY}/${env.IMAGE_NAME}:latest"
            }
        }
    }

    post {
        success {
            echo "Pipeline succeeded! Docker image pushed successfully."
        }
    }
}
