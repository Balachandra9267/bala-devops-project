pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Getting source code from GitHub'
            }
        }

        stage('Build') {
            steps {
                echo 'Building Bala DevOps Project'
            }
        }

        stage('Test') {
            steps {
                sh 'test -s index.html'
                sh 'grep -q "Bala DevOps Project" index.html'
                echo 'Website test successful!'
            }
        }

        stage('Deploy Preparation') {
            steps {
                echo 'Application is ready for deployment'
            }
        }
    }

    post {
        success {
            echo 'CI Pipeline Completed Successfully!'
        }
        failure {
            echo 'Pipeline Failed!'
        }
    }
}
