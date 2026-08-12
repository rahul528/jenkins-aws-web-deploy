pipeline {
    agent any
    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }
        stage('Build') {
            steps {
                echo 'Archiving static web artifacts..'
                sh 'tar -czf website.tar.gz index.html'
            }
        }
    }
}
