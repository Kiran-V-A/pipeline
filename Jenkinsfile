
pipeline {
    agent any

    environment {
        REGISTRY = "localhost:5000"
        IMAGE_NAME = "student-demo-app"

        // Python executable path
        PYTHON = "C:/Users/avkir/AppData/Local/Python/pythoncore-3.15-64/python.exe"
    }

    options {
        skipDefaultCheckout(true)
    }

    stages {

        // STAGE 1: Checkout source code from GitHub
        stage('1. Checkout Code') {
            steps {
                echo "Downloading source code from GitHub..."
                checkout scm
            }
        }

        // STAGE 2: Python application build and test
        stage('2. Application Build & Test') {
            steps {
                echo "Checking Python version..."

                bat '"%PYTHON%" --version'

                echo "Verifying Python syntax..."

                bat '"%PYTHON%" -m py_compile app.py'

                echo "Python syntax verification successful!"
            }
        }

        // STAGE 3: Build and tag Docker image
        stage('3. Build & Tag Docker Image') {
            steps {
                echo "Building Docker image..."

                bat "docker build -t ${env.REGISTRY}/${env.IMAGE_NAME}:${env.BUILD_NUMBER} -t ${env.REGISTRY}/${env.IMAGE_NAME}:latest ."

                echo "Docker image built successfully!"
            }
        }

        // STAGE 4: Push Docker image to local registry
        stage('4. Push Image to Registry') {
            steps {
                echo "Pushing versioned Docker image..."

                bat "docker push ${env.REGISTRY}/${env.IMAGE_NAME}:${env.BUILD_NUMBER}"

                echo "Pushing latest Docker image..."

                bat "docker push ${env.REGISTRY}/${env.IMAGE_NAME}:latest"

                echo "Docker images pushed successfully!"
            }
        }
    }

    // POST BUILD ACTIONS
    post {
        success {
            echo "===================================="
            echo "PIPELINE EXECUTED SUCCESSFULLY!"
            echo "Image: ${env.REGISTRY}/${env.IMAGE_NAME}:${env.BUILD_NUMBER}"
            echo "===================================="
        }

        failure {
            echo "===================================="
            echo "PIPELINE FAILED!"
            echo "Check Console Output for errors."
            echo "===================================="
        }

        always {
            echo "Jenkins Pipeline execution completed."
        }
    }
}
