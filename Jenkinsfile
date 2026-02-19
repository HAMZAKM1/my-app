pipeline {
    agent any

    environment {
        IMAGE_NAME = "my-app"
        CONTAINER_NAME = "my-app-container"
        PORT = "3000"
    }

    stages {
        stage('Build') {
            steps {
                script {
                    echo "Building Docker image..."
                    sh "docker build -t ${IMAGE_NAME} ."
                }
            }
        }

        stage('Test') {
            steps {
                script {
                    echo "Installing dependencies and running tests..."
                    sh "npm install"
                    // Uncomment if you have tests: sh "npm test"
                }
            }
        }

        stage('Deploy') {
            steps {
                script {
                    echo "Stopping previous container (if any)..."
                    sh "docker stop ${CONTAINER_NAME} || true"
                    sh "docker rm ${CONTAINER_NAME} || true"

                    echo "Running new container..."
                    sh "docker run -d -p ${PORT}:${PORT} --name ${CONTAINER_NAME} ${IMAGE_NAME}"
                }
            }
        }
    }

    post {
        success {
            echo "Pipeline completed successfully! App is running on port ${PORT}."
        }
        failure {
            echo "Pipeline failed. Check the logs."
        }
    }
}
