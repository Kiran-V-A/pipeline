
pipeline {
    agent any

    environment {
        REGISTRY = "localhost:5000"
        IMAGE_NAME = "student-demo-app"
    }

    stages {

        stage('1. Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('2. Application Build & Test') {
            steps {
                echo "Verifying Python syntax..."
                bat 'python -m py_compile app.py'
            }
        }

        stage('3. Build & Tag Docker Image') {
            steps {
                echo "Building image tagged with Build #${env.BUILD_NUMBER} and latest..."

                bat "docker build -t ${env.REGISTRY}/${env.IMAGE_NAME}:${env.BUILD_NUMBER} -t ${env.REGISTRY}/${env.IMAGE_NAME}:latest ."
            }
        }

        stage('4. Push Image to Registry') {
            steps {
                echo "Pushing versioned and latest tags to local registry..."

                bat "docker push ${env.REGISTRY}/${env.IMAGE_NAME}:${env.BUILD_NUMBER}"

                bat "docker push ${env.REGISTRY}/${env.IMAGE_NAME}:latest"
            }
        }
    }

    post {
        success {
            echo "Pipeline succeeded! Image ${env.REGISTRY}/${env.IMAGE_NAME}:${env.BUILD_NUMBER} is available locally and in the registry."
        }
    }
}

