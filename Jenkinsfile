
pipeline {
    agent any

    tools {
        jdk 'JDK21'
        maven 'Maven3'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Maven Build') {
            steps {
                bat 'mvn -B clean package'
            }
        }

        stage('Docker Verification') {
            steps {
                bat 'docker version'
            }
        }

        stage('Docker Build') {
            steps {
                bat '''
                    docker build -t sushmitha416/area-of-triangle1:latest .
                    if errorlevel 1 exit /b 1
                '''
            }
        }

        stage('DockerHub Login and Push') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials1',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_TOKEN'
                )]) {
                    bat '''
                        docker logout

                        powershell -NoProfile -NonInteractive -ExecutionPolicy Bypass -Command "$env:DOCKER_TOKEN | docker login --username $env:DOCKER_USER --password-stdin"

                        if errorlevel 1 exit /b 1

                        docker push sushmitha416/area-of-triangle1:latest

                        if errorlevel 1 exit /b 1

                        docker logout
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: Triangle application built and pushed to Docker Hub.'
        }

        failure {
            echo 'FAILURE: Check Jenkins Console Output.'
        }

        always {
            echo 'Pipeline execution completed.'
        }
    }
}
