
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
                    def versionFile = readFile('VERSION')
                    def versions = [:]

                    versionFile.split('\n').each { line ->
                        def parts = line.trim().split('=', 2)

                        if (parts.length == 2) {
                            versions[parts[0].trim()] = parts[1].trim()
                        }
                    }

                    env.FRONTEND_VERSION = versions['FRONTEND_VERSION']
                    env.BACKEND_VERSION = versions['BACKEND_VERSION']

                    if (!env.FRONTEND_VERSION || !env.BACKEND_VERSION) {
                        error('Frontend or Backend version missing in VERSION file')
                    }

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
                          -t ${FRONTEND_IMAGE}:${FRONTEND_VERSION} .
                    """
                }
            }
        }

        stage('Build Backend') {
            steps {
                dir("${BACKEND_DIR}") {
                    sh """
                        docker build \
                          -t ${BACKEND_IMAGE}:${BACKEND_VERSION} .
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

                        docker push ${FRONTEND_IMAGE}:${FRONTEND_VERSION}
                        docker push ${BACKEND_IMAGE}:${BACKEND_VERSION}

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
                          ${FRONTEND_CONTAINER}=${FRONTEND_IMAGE}:${FRONTEND_VERSION} \
                          -n ${NAMESPACE}

                        kubectl set image deployment/${BACKEND_DEPLOYMENT} \
                          ${BACKEND_CONTAINER}=${BACKEND_IMAGE}:${BACKEND_VERSION} \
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
            echo "Frontend version: ${FRONTEND_VERSION}"
            echo "Backend version: ${BACKEND_VERSION}"
        }
    }
}
