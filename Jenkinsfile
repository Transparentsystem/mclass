
pipeline {
    agent any

    tools {
        maven 'maven 3.9.12'
    }

    environment {
        DOCKER_IMAGE = "demo-app"
        CONTAINER_NAME = "springboot-container"
        JAR_FILE_NAME = "app.jar"
        PORT = "8081"

        REMOTE_USER = "ec2-user"
        REMOTE_HOST = "13.210.223.164"
        REMOTE_DIR = "/home/ec2-user/deploy"

        SSH_CREDENTIALS_ID = "949b3e6a-e8f5-4763-a430-1517df1c2b37"
    }

    stages {

        // 1. GitHub 소스코드 가져오기
        stage('Git Checkout') {
            steps {
                checkout scm
            }
        }

        // 2. Maven 빌드
        stage('Maven Build') {
            steps {
                sh 'mvn clean package -DskipTests'
            }
        }

        // 3. JAR 파일 준비
        stage('Prepare Jar') {
            steps {
                sh '''
                    cp target/demo-0.0.1-SNAPSHOT.jar ${JAR_FILE_NAME}
                    ls -lh ${JAR_FILE_NAME}
                '''
            }
        }

        // 4. 운영 서버에 JAR 및 Dockerfile 전송
        stage('Copy to Remote Server') {
            steps {
                sshagent(credentials: [env.SSH_CREDENTIALS_ID]) {
                    sh '''
                        ssh -o StrictHostKeyChecking=no \
                            -o UserKnownHostsFile=/dev/null \
                            ${REMOTE_USER}@${REMOTE_HOST} \
                            "mkdir -p ${REMOTE_DIR}"

                        scp -o StrictHostKeyChecking=no \
                            -o UserKnownHostsFile=/dev/null \
                            ${JAR_FILE_NAME} Dockerfile \
                            ${REMOTE_USER}@${REMOTE_HOST}:${REMOTE_DIR}/
                    '''
                }
            }
        }

        // 5. 운영 서버 Docker 빌드 및 실행
        stage('Remote Docker Build & Deploy') {
            steps {
                sshagent(credentials: [env.SSH_CREDENTIALS_ID]) {
                    sh '''
                        ssh -o StrictHostKeyChecking=no \
                            -o UserKnownHostsFile=/dev/null \
                            ${REMOTE_USER}@${REMOTE_HOST} \
                            "cd ${REMOTE_DIR} && \
                            (docker rm -f ${CONTAINER_NAME} || true) && \
                            docker build -t ${DOCKER_IMAGE} . && \
                            docker run -d \
                            --name ${CONTAINER_NAME} \
                            -p ${PORT}:${PORT} \
                            ${DOCKER_IMAGE}"
                    '''
                }
            }
        }
    }

    // 6. 빌드 결과 확인
    post {
        success {
            echo '===================================='
            echo 'BUILD AND DEPLOY SUCCESS!'
            echo '===================================='
        }

        failure {
            echo '===================================='
            echo 'BUILD OR DEPLOY FAILED!'
            echo 'Check Console Output.'
            echo '===================================='
        }
    }
}
