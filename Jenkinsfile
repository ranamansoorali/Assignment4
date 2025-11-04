pipeline {
  agent any

  options {
    timestamps()
  }

  stages {
    stage('Show Node version with name') {
      steps {
        script {
          docker.image('node:14.1').inside {
            sh '''
              NODE_VER=$(node -v | sed 's/^v//' | cut -d. -f1,2)
              echo "Node ${NODE_VER} zubair"
            '''
          }
        }
      }
    }

    stage('Show Maven version with name') {
      steps {
        script {
          docker.image('maven:3.8.8-eclipse-temurin-17').inside {
            sh '''
              MVN_VER=$(mvn -v | head -n1 | awk '{print $3}')
              echo "Maven ${MVN_VER} zubair"
            '''
          }
        }
      }
    }
  }
}


