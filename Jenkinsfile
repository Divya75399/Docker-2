pipeline {
    agent any

    stages {

        stage('Build Backend Image') {
            steps {
                bat 'docker build -t quickblog-backend ./Backend'
            }
        }

        stage('Build Frontend Image') {
            steps {
                bat 'docker build -t quickblog-frontend ./client'
            }
        }

        stage('Deploy Backend') {
            steps {
                bat '''
                docker rm -f quickblog-backend || exit 0
                docker run -d --name quickblog-backend -p 3000:3000 quickblog-backend
                '''
            }
        }

        stage('Deploy Frontend') {
            steps {
                bat '''
                docker rm -f quickblog-frontend || exit 0
                docker run -d --name quickblog-frontend -p 8081:80 quickblog-frontend
                '''
            }
        }

        stage('Verify') {
            steps {
                bat 'docker ps'
            }
        }
    }
}
