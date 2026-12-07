pipeline {
    agent any

    stages {
        stage('SCM Checkout') {
            steps {
                retry(3) {
                    git branch: 'main', url: 'https://github.com/sandanuwan99/GitHub-Docker-and-Jenkins-CI-CD-Pipeline'
                }
            }
        }
        stage('Build Docker Image') {
            steps {
                sh 'docker build -t sandanuwan99/nodeapp-cuban:${BUILD_NUMBER} .'
            }
        }
        stage('Login to Docker Hub') {
            steps {
                withCredentials([string(credentialsId: 'sandanuwan99', variable: 'samindocker')]) {
                    sh 'echo $samindocker | docker login -u sandanuwan99 --password-stdin'
                }
            }
        }
        stage('Push Image') {
            steps {
                sh 'docker push sandanuwan99/nodeapp-cuban:${BUILD_NUMBER}'
            }
        }
    }
    post {
        always {
            sh 'docker logout'
        }
    }
}