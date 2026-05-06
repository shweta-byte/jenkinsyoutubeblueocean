pipeline {
  agent any
  stages {
    stage('Build') {
      steps {
        sh '''pwd
date'''
      }
    }

    stage('test') {
      parallel {
        stage('test') {
          steps {
            echo 'teststep'
          }
        }

        stage('test par') {
          steps {
            echo 'test parallel'
          }
        }

      }
    }

    stage('deploy/print message') {
      steps {
        echo 'deploy'
        sleep 30
      }
    }

  }
}