// Jenkinsfile - the CI pipeline for this repository, stored as code.
//
// Mission 5: complete the TODOs. Keep the four stages and their names:
//   Checkout -> Test -> Build Docker Image -> Save Image Info
//
// This file already runs as it is (every TODO stage just prints a message),
// so Jenkins can do its first build before you complete it.

pipeline {
    agent any

    options {
        // We check out the code ourselves in the Checkout stage.
        skipDefaultCheckout(true)
    }

    environment {
        IMAGE_NAME = 'devops-flask-app'
        IMAGE_TAG = "${IMAGE_NAME}:${BUILD_NUMBER}"
       
    }

    stages {
        stage('Checkout') {
            steps {
                // Gets the code of the branch this job is configured to watch.
                checkout scm
            }
        }

        stage('Test') {
            steps {
              
                sh '''
                  python3 -m venv .venv
                  . .venv/bin/activate
                  pip install -r requirements-dev.txt
                  pytest -q 
               ''' 
          
            }
        }

        stage('Build Docker Image') {
            steps {
                
                sh 'docker build -t ${IMAGE_TAG} .'
            }
        }

        stage('Save Image Info') {
            steps {
               
                sh 'echo "${IMAGE_TAG}" > last-image.txt'
                archiveArtifacts artifacts: 'last-image.txt'
            }
        }
    }

    post {
        always {
            echo "Build #${env.BUILD_NUMBER} finished with result: ${currentBuild.currentResult}"
        }
    }

    // Optional extension (only if your mentor asks): add a stage that pushes the image
    // to Docker Hub. Store your Docker Hub token in Jenkins Credentials - never in this file.
}
