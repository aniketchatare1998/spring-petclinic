
pipeline {
    agent any

    environment {
        AWS_REGION = 'ap-south-1'
        ECR_REPO = '105534390838.dkr.ecr.ap-south-1.amazonaws.com/petclinic'
        IMAGE_TAG = "${BUILD_NUMBER}"
        GITOPS_REPO = 'https://github.com/aniketchatare1998/petclinic-gitops.git'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t petclinic:${IMAGE_TAG} .'
            }
        }

        stage('ECR Login') {
            steps {
                sh '''
                aws ecr get-login-password --region ${AWS_REGION} |
                docker login --username AWS --password-stdin 105534390838.dkr.ecr.ap-south-1.amazonaws.com
                '''
            }
        }

        stage('Docker Tag') {
            steps {
                sh 'docker tag petclinic:${IMAGE_TAG} ${ECR_REPO}:${IMAGE_TAG}'
            }
        }

        stage('Push to ECR') {
            steps {
                sh 'docker push ${ECR_REPO}:${IMAGE_TAG}'
            }
        }

        stage('Update GitOps') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'github-gitops-pat',
                    usernameVariable: 'GIT_USERNAME',
                    passwordVariable: 'GIT_PASSWORD'
                )]) {
                    sh '''
                    set -e
                    set +x
                    rm -rf gitops
                    git clone ${GITOPS_REPO} gitops

                    cd gitops

                    git config user.name "Jenkins"
                    git config user.email "jenkins@example.com"

                    sed -i "s/^  tag:.*/  tag: \\"${IMAGE_TAG}\\"/" values.yaml

                    git add values.yaml
                    git commit -m "Update Petclinic image to ${IMAGE_TAG}"

                    cat > .git-askpass <<'EOF'
#!/bin/sh
case "$1" in
  *Username*) echo "$GIT_USERNAME" ;;
  *Password*) echo "$GIT_PASSWORD" ;;
esac
EOF

                    chmod 700 .git-askpass
                    GIT_ASKPASS="$PWD/.git-askpass" GIT_TERMINAL_PROMPT=0 git push origin main
                    rm -f .git-askpass
                    '''
                }
            }
        }
    }
}

