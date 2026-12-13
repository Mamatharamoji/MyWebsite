
pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Fetching source code from GitHub'
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Building the registration website'
                bat 'dir'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing the website'

                bat '''
                if exist index.html (
                    echo Registration website file found
                ) else (
                    echo Registration website file missing
                    exit /b 1
                )
                '''
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deployment demonstration completed'
            }
        }
    }
}
