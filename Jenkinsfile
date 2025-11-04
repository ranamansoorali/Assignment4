pipeline {
  agent any

  stages {
    stage('Show Node version with name') {
      steps {
        script {
          def nodeImage = docker.image('node:14.1')
          nodeImage.inside {
            sh '''
              NODE_VER=$(node -v | sed 's/^v//' | cut -d. -f1,2)
              echo "Node ${NODE_VER} Rana"
            '''
          }
        }
      }
    }

    stage('Show Maven version with name') {
      steps {
        script {
          def mavenImage = docker.image('maven:3.8.8-eclipse-temurin-17')
          mavenImage.inside {
            sh '''
              MVN_VER=$(mvn -v | head -n1 | awk '{print $3}')
              echo "Maven ${MVN_VER} Rana"
            '''
          }
        }
      }
    }
  }
}
