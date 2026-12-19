pipeline {
    agent any

    stages {
        stage("Fetch Data") {
            steps {
                git branch: 'main', url: 'https://github.com/PatelViraj3010/ML_Model_Deploy.git'
            }
        }

        stage("Build Docker Image") {
            steps {
                sh "docker build -t patelviraj18x/house_price:${BUILD_NUMBER} ."
            }
        }

        stage("Login to Docker Hub and Push") {
            steps {
                script {
                    withCredentials([usernamePassword(
                        credentialsId: 'd70d8b7c-1778-4d85-8702-66f637ef5f86',
                        passwordVariable: 'DOCKER_PASSWORD',
                        usernameVariable: 'DOCKER_USERNAME'
                    )]) {
                        sh 'echo "$DOCKER_PASSWORD" | docker login -u "$DOCKER_USERNAME" --password-stdin'
                        sh "docker push patelviraj18x/house_price:${BUILD_NUMBER}"
                    }
                }
            }
        }

        stage("Update Image to Minikube") {
            steps {
                sh "kubectl set image deployment/house-price python=patelviraj18x/house_price:${BUILD_NUMBER}"
            }
        }
    }
}
