pipeline {
  agent any
  stages {
    stage('Build') {
      steps {
        echo 'build completed'
      }
    }

    stage('Tests') {
      parallel {
        stage('Test1') {
          steps {
            echo 'test1 completed'
          }
        }

        stage('Test2') {
          steps {
            echo 'test2 completed'
          }
        }

      }
    }

    stage('Deploy') {
      steps {
        input(message: 'Are you sure to deploy?', ok: 'yes, iam sure')
        echo 'deployment completed'
      }
    }

    stage('Notify for new build') {
      steps {
        echo 'New build completed'
      }
    }

  }
}