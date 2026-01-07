pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t docker-jenkins-app .'
            }
        }

        stage('Docker Run') {
            steps {
                sh '''
                  docker rm -f docker-jenkins-app || true
                  docker run -d -p 80:80 --name docker-jenkins-app docker-jenkins-app
                '''
            }
        }
    }
}
