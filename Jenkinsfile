pipeline {
  agent any

  environment {
    DEPLOY_DIR = '/var/www/html'
  }
  stages{
    stage('Checkout') {
      steps {
        checkout scm
      }
    }
    stage('Build'){
      steps{
        echo'Archiving static web artifacts...'
        sh 'tar -czf website.tar.gz index.html'
      }
    }
    stage('Test'){
          steps{
            echo 'Validating website integrity...'
            sh 'test -f index.html'
            sh 'grep -q -i "<html>" index.html'
          }
    }
    stage('Deploy'){
      steps{
        echo 'Deploying to AWS Nginx server...'
        sh "tar -xzf website.tar.gz -C ${DEPLOY_DIR}/"
      }
    }
    stage('Verify'){
      steps {
        echo 'Verifying live deployment HTTP response...'
        sh 'curl -sIL http://localhost | grep "200 OK"'
      }
    }
  }
  post{
    success {
      echo 'Website deployed successfully!'
    }
    failure {
      echo 'Deployment pipeline failure.'
    }
  }
}
