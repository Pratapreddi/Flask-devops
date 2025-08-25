pipeline {
    agent any

    environment {
        DOCKER_IMAGE = "flask-image:v1"
        DOCKERHUB_REPO = "pratapreddy007/flask-image"
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/Pratapreddi/Flask-devops.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    sh "docker build -t flask-image:v1 ."
                }
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'docker-secert', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
                    sh """
                        echo $DOCKER_PASS | docker login -u $DOCKER_USER --password-stdin
                        docker tag $DOCKER_IMAGE $DOCKERHUB_REPO:latest
                        docker push $DOCKERHUB_REPO:latest
                    """
                }
            }
        }

        stage('Deploy on EC2') {
            steps {
                sshagent(['ec2-ssh']) {
                    sh """
                        ssh -o StrictHostKeyChecking=no ec2-user@65.1.127.9 '
                        docker pull $DOCKERHUB_REPO:latest &&
                        docker rm -f flask-app || true &&
                        docker run -d -p 5000:5000 --name flask-app $DOCKERHUB_REPO:latest
                        '
                    """
                }
            }
        }
    }
}

