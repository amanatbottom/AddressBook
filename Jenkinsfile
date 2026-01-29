pipeline {
  agent any

  environment {
    APP = 'addressbook-minimal'
    DOCKERHUB_NAMESPACE = '<your-dockerhub-username>'   // TODO
    TAG = "${env.BUILD_NUMBER}"
  }

  tools {
    maven 'Maven'
  }

  stages {
    stage('Checkout') {
      steps {
        git branch: 'main', url: 'https://github.com/<your-username>/addressbook-minimal.git' // TODO
      }
    }

    stage('Build & Test (Java 25)') {
      steps {
        sh 'java -version'
        sh 'mvn -B clean package'
      }
      post {
        always { junit 'target/surefire-reports/*.xml' }
        success { archiveArtifacts artifacts: 'target/*.jar', fingerprint: true }
      }
    }

    stage('Docker Build') {
      steps {
        sh 'docker build -t ${APP}:${TAG} .'
      }
    }

    stage('Docker Push (Docker Hub)') {
      steps {
        withDockerRegistry(credentialsId: 'docker-cred') {
          sh '''
            docker tag ${APP}:${TAG} ${DOCKERHUB_NAMESPACE}/${APP}:${TAG}
            docker push ${DOCKERHUB_NAMESPACE}/${APP}:${TAG}
          '''
        }
      }
    }
  }
}
