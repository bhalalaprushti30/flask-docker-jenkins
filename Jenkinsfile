pipeline {
    agent any

    environment {
        IMAGE_NAME = 'yourdockerhubusername/flask-docker-jenkins'
        DOCKER_CREDENTIALS = 'dockerhub-creds'
    }

    stages {
        stage('Clone Repo') {
            steps {
                echo 'Cloning from GitHub...'
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    docker.build("${IMAGE_NAME}")
                }
            }
        }

        stage('Push to Docker Hub') {
            steps {
                script {
                    docker.withRegistry('https://index.docker.io/v1/', DOCKER_CREDENTIALS) {
                        docker.image("${IMAGE_NAME}").push('latest')
                    }
                }
            }
        }
    }
}
