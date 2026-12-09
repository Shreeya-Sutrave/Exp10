
pipeline {
    agent any

    environment {
        REGISTRY = "localhost:5000"
        IMAGE_NAME = "abh-app"

        PYTHON = "C:\\Users\\student\\AppData\\Roaming\\uv\\python\\cpython-3.14.7-windows-x86_64-none\\python.exe"

        DOCKER = "C:\\Users\\student\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe"

        PATH = "C:\\Users\\student\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin;${env.PATH}"
    }

    stages {

        stage('1. Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('2. Application Build & Test') {
            steps {
                bat '"%PYTHON%" app.py'
            }
        }

        stage('3. Check Docker') {
            steps {
                bat '"%DOCKER%" --version'
                bat 'where docker-credential-desktop'
                bat 'where docker-credential-wincred'
            }
        }

        stage('4. Build & Tag Docker Image') {
            steps {
                bat '"%DOCKER%" build -t %REGISTRY%/%IMAGE_NAME%:%BUILD_NUMBER% .'
            }
        }

        stage('5. Push Image to Registry') {
            steps {
                bat '"%DOCKER%" push %REGISTRY%/%IMAGE_NAME%:%BUILD_NUMBER%'
            }
        }
    }

    post {
        success {
            echo "Pipeline succeeded!"
            echo "Docker image: localhost:5000/abh-app:${BUILD_NUMBER}"
        }

        failure {
            echo "Pipeline failed. Check the stage logs for details."
        }
    }
}
