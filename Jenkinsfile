pipeline {
    agent any // 어떤 서버에서든 실행 가능

    tools {
        maven 'maven 3.9.12' // Jenkins Tools에 등록한 이름
    }

    environment {
        DOCKER_IMAGE = "demo-app"
        CONTAINER_NAME = "springboot-container"
        JAR_FILE_NAME = "app.jar"
    }

    stages {
        stage('Git Checkout') {
            steps {
                // Jenkins가 연결된 Git 저장소에서 최신 코드 체크아웃
                checkout scm
            }
        }
    }
}