pipeline {
    agent any

    stages {

        stage('Clone Confirmation') {
            steps {
                echo 'Repository cloned successfully!'
            }
        }

        stage('List Files') {
            steps {
                sh 'ls -la'
            }
        }

        stage('Build Stage') {
            steps {
                echo 'Build process running...'
            }
        }

    }
}
