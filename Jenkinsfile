e cho "pipeline {
    agent any

    environment {
        IMAGE_NAME = 'notify-web-image'
        CONTAINER_NAME = 'notify-web-container'
        PORT = '8085'
        LOG_FILE = 'build_logs.txt'
        CHAT_WEBHOOK = 'https://chat.googleapis.com/v1/spaces/SPACE_ID/messages?key=KEY&token=TOKEN&messageReplyOption=REPLY_MESSAGE_FALLBACK_TO_NEW_THREAD'
    }

    stages {
        stage('Clone Repository') {
            steps {
                echo 'Cloning repository...'
                git branch: 'main', url: 'https://github.com/BaseerMughal/notify-deploy-pipeline.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                echo 'Building Docker image...'
                sh 'docker build -t ${IMAGE_NAME} .'
            }
        }

        stage('Run Docker Container') {
            steps {
                echo 'Running Docker container on port ${PORT}...'
                sh '''
                    if [ $(docker ps -aq -f name=${CONTAINER_NAME}) ]; then
                        docker stop ${CONTAINER_NAME} || true
                        docker rm ${CONTAINER_NAME} || true
                    fi
                    docker run -d --name ${CONTAINER_NAME} -p ${PORT}:80 ${IMAGE_NAME}
                '''
            }
        }

        stage('Write Build Log') {
            steps {
                echo 'Logging build info...'
                script {
                    def time = new Date().format('yyyy-MM-dd HH:mm:ss')
                    sh '''
                        echo '-------------------------------------------' >> ${LOG_FILE}
                        echo 'Build #${BUILD_NUMBER}' >> ${LOG_FILE}
                        echo 'Status: SUCCESS' >> ${LOG_FILE}
                        echo 'Date: ${time}' >> ${LOG_FILE}
                        echo 'URL: ${BUILD_URL}' >> ${LOG_FILE}
                    '''
                }
            }
        }
    }

    post {
        success {
            echo '✅ Build successful! Sending notifications...'
            emailext (
                to: '230975@students.au.edu.pk',
                subject: '✅ Jenkins Build SUCCESS',
                body: 'The Jenkins build completed successfully. Container running on port ${PORT}.'
            )
            sh '''
                curl -X POST -H 'Content-Type: application/json' \
                -d '{"text": "✅ Jenkins Build SUCCESS for ${JOB_NAME} #${BUILD_NUMBER}"}' \
                ${CHAT_WEBHOOK}
            '''
        }

        failure {
            echo '❌ Build failed! Sending notifications...'
            emailext (
                to: '230975@students.au.edu.pk',
                subject: '❌ Jenkins Build FAILED',
                body: 'The Jenkins build failed. Please check logs.'
            )
            sh '''
                curl -X POST -H 'Content-Type: application/json' \
                -d '{"text": "❌ Jenkins Build FAILED for ${JOB_NAME} #${BUILD_NUMBER}"}' \
                ${CHAT_WEBHOOK}
            '''
        }
    }
}" > Jenkinsfile
