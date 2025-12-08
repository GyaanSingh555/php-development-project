pipeline {
  agent any
  stages {
    stage('Checkout') {
      steps {
        git(url: 'https://github.com/GyaanSingh555/php-development-project', branch: 'master')
      }
    }

    stage('Error') {
      steps {
        sh 'ls -la'
      }
    }

  }
}