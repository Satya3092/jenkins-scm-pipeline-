pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out source code'
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Build stage started'
                sh 'ls -l'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing stage started'
                sh 'echo Testing application'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deployment stage started'
                sh 'echo Application deployed successfully'
            }
        }
    }
}
