pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Docker Build') {
            steps {
                sh '''
                    docker build -t petclinic:${BUILD_NUMBER} .
                '''
            }
        }

        stage('Verify Image') {
            steps {
                sh 'docker images'
            }
        }
    }

    post {
        success {
            echo 'Petclinic Docker image build successful!'
        }
        failure {
            echo 'Pipeline failed. Check console output.'
        }
    }
}
