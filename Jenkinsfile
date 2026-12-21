```groovy
pipeline {
    agent any

    environment {
        REGISTRY = "localhost:5000"
        IMAGE_NAME = "student-demo-app"

        PYTHON = "C:/Users/avkir/AppData/Local/Python/pythoncore-3.15-64/python.exe"

        DOCKER = "C:/Users/avkir/AppData/Local/Programs/DockerDesktop/resources/bin/docker.exe"
    }

    options {
        skipDefaultCheckout(true)
    }

    stages {

        stage('1. Checkout Code') {
            steps {
                echo "Downloading source code from GitHub..."
                checkout scm
                echo "Source code downloaded successfully!"
            }
        }

        stage('2. Application Build & Test') {
            steps {
                echo "Checking Python version..."
                bat '"%PYTHON%" --version'

                echo "Verifying Python syntax..."
                bat '"%PYTHON%" -m py_compile app.py'

                echo "Python syntax verification successful!"
            }
        }

        stage('3. Build & Tag Docker Image') {
            steps {
                echo "Checking Docker version..."
                bat '"%DOCKER%" --version'

                echo "Building Docker image..."

                bat '"%DOCKER%" build -t %REGISTRY%/%IMAGE_NAME%:%BUILD_NUMBER% -t %REGISTRY%/%IMAGE_NAME%:latest .'

                echo "Docker image built successfully!"
            }
        }

        stage('4. Push Image to Registry') {
            steps {
                echo "Pushing versioned Docker image..."

                bat '"%DOCKER%" push %REGISTRY%/%IMAGE_NAME%:%BUILD_NUMBER%'

                echo "Pushing latest Docker image..."

                bat '"%DOCKER%" push %REGISTRY%/%IMAGE_NAME%:latest'

                echo "Docker images pushed successfully!"
            }
        }
    }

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
```
