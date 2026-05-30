pipeline {
  agent any

  stages {
    stage('Checkout Code') {
      steps {
       git branch:'main', url:'https://github.com/Kathirvel-I21/python.git'

      }
    }

    stage('Build') {
      steps {
        echo 'Building Project'

      }
    }

    stage('Run') {
      steps {
        echo 'Running Application...'

      }
    }
  }
}
