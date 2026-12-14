
pipeline {
    agent any

    environment {
        DOCKERHUB_USER = 'zenuxstudio'
        NAMESPACE = 'node-app'

        FRONTEND_IMAGE = 'zenuxstudio/task-board-pro-frontend'
        BACKEND_IMAGE  = 'zenuxstudio/task-board-pro-backend'

        FRONTEND_DEPLOYMENT = 'task-board-frontend'
        BACKEND_DEPLOYMENT  = 'task-board-backend'

        FRONTEND_CONTAINER = 'task-board-frontend'
        BACKEND_CONTAINER  = 'task-board-backend'

        FRONTEND_DIR = 'frontend'
        BACKEND_DIR = 'backend'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Set Image Tags') {
            steps {
                script {
                    def versions = readProperties file: 'VERSION'

                    env.FRONTEND_VERSION = versions.FRONTEND_VERSION
                    env.BACKEND_VERSION = versions.BACKEND_VERSION

                    echo "Frontend version: ${env.FRONTEND_VERSION}"
                    echo "Backend version: ${env.BACKEND_VERSION}"
        }
    }
}

        stage('Build Frontend') {
            steps {
                dir("${FRONTEND_DIR}") {
                    sh """
                        docker build \
                          --build-arg VITE_API_URL=https://api.taskboard-k8s.zenux.in/api \
                          --build-arg VITE_SOCKET_URL=https://api.taskboard-k8s.zenux.in \
                          -t ${FRONTEND_IMAGE}:${IMAGE_TAG} .
                    """
                }
            }
        }

        stage('Build Backend') {
            steps {
                dir("${BACKEND_DIR}") {
                    sh """
                        docker build \
                          -t ${BACKEND_IMAGE}:${IMAGE_TAG} .
                    """
                }
            }
        }

        stage('Push Images') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'zenux-dockerhub',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {
                    sh """
                        echo "$DOCKER_PASS" | docker login \
                          -u "$DOCKER_USER" --password-stdin

                        docker push ${FRONTEND_IMAGE}:${IMAGE_TAG}
                        docker push ${BACKEND_IMAGE}:${IMAGE_TAG}

                        docker logout
                    """
                }
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                withCredentials([
                    file(
                        credentialsId: 'vultr-kubeconfig',
                        variable: 'KUBECONFIG'
                    )
                ]) {
                    sh """
                        kubectl set image deployment/${FRONTEND_DEPLOYMENT} \
                          ${FRONTEND_CONTAINER}=${FRONTEND_IMAGE}:${IMAGE_TAG} \
                          -n ${NAMESPACE}

                        kubectl set image deployment/${BACKEND_DEPLOYMENT} \
                          ${BACKEND_CONTAINER}=${BACKEND_IMAGE}:${IMAGE_TAG} \
                          -n ${NAMESPACE}
                    """
                }
            }
        }

        stage('Verify Deployment') {
            steps {
                withCredentials([
                    file(
                        credentialsId: 'vultr-kubeconfig',
                        variable: 'KUBECONFIG'
                    )
                ]) {
                    sh """
                        kubectl rollout status deployment/${FRONTEND_DEPLOYMENT} \
                          -n ${NAMESPACE} --timeout=180s

                        kubectl rollout status deployment/${BACKEND_DEPLOYMENT} \
                          -n ${NAMESPACE} --timeout=180s
                    """
                }
            }
        }
    }

    post {
        success {
            echo 'Deployment completed successfully!'
        }

        failure {
            echo 'Pipeline failed. Check the Jenkins console output.'
        }

        always {
            echo "Build: ${BUILD_NUMBER}"
            echo "Image tag: ${IMAGE_TAG}"
        }
    }
}
