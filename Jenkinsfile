pipeline {
    agent any

    options {
        skipDefaultCheckout(true)
    }

    environment {
        // Replace YOUR_DOCKERHUB_USERNAME with your Docker Hub username.
        DOCKER_IMAGE = 'YOUR_DOCKERHUB_USERNAME/jenkins-docker-demo'
        IMAGE_TAG = "build-${BUILD_NUMBER}"
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/YOUR_GITHUB_USERNAME/jenkins-docker-demo.git'
            }
        }

        stage('Application Build') {
            steps {
                echo 'Building Java application...'
                bat 'mvn -B clean package'
            }
        }

        stage('Docker Image Build') {
            steps {
                echo 'Building Docker image...'
                bat 'docker build -t "%DOCKER_IMAGE%:%IMAGE_TAG%" .'
            }
        }

        stage('Docker Image Tagging') {
            steps {
                bat 'docker tag "%DOCKER_IMAGE%:%IMAGE_TAG%" "%DOCKER_IMAGE%:latest"'
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-creds',
                    usernameVariable: 'DOCKER_USERNAME',
                    passwordVariable: 'DOCKER_PASSWORD'
                )]) {
                    bat '''
                        @echo off
                        echo %DOCKER_PASSWORD%| docker login -u %DOCKER_USERNAME% --password-stdin
                        if errorlevel 1 exit /b 1
                        docker push "%DOCKER_IMAGE%:%IMAGE_TAG%"
                        if errorlevel 1 exit /b 1
                        docker push "%DOCKER_IMAGE%:latest"
                        if errorlevel 1 exit /b 1
                        docker logout
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'Docker image successfully pushed to Docker Hub!'
        }
        failure {
            echo 'Pipeline failed. Check the Jenkins console output.'
        }
    }
}
