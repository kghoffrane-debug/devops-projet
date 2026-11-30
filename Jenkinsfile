
pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
        skipDefaultCheckout(true)
    }

    environment {
        IMAGE_NAME = 'quiz-devops-dev'
        CONTAINER_NAME = "quiz-devops-dev-${BUILD_NUMBER}"
        APP_PORT = '5001'
        DOCKER_BIN = 'C:\\Users\\HP\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
                bat 'git rev-parse HEAD > commit.txt'
            }
        }

        stage('Setup & Verify') {
            steps {
                echo 'Checking Docker CLI...'

                bat '"%DOCKER_BIN%" --version'

                echo 'Checking Docker Desktop connection...'

                bat '"%DOCKER_BIN%" info'
            }
        }

        stage('Build Docker Image') {
            steps {
                echo "Building image %IMAGE_NAME%:%BUILD_NUMBER%"

                bat '"%DOCKER_BIN%" build --tag %IMAGE_NAME%:%BUILD_NUMBER% .'
            }
        }

        stage('Run Container') {
            steps {
                bat '''
                "%DOCKER_BIN%" rm -f "%CONTAINER_NAME%" 2>NUL
                "%DOCKER_BIN%" run -d --name "%CONTAINER_NAME%" -p %APP_PORT%:5000 "%IMAGE_NAME%:%BUILD_NUMBER%"
                '''
            }
        }

        stage('Smoke Test') {
            steps {
                script {
                    boolean success = false

                    for (int attempt = 1; attempt <= 10; attempt++) {
                        echo "Smoke Test attempt ${attempt}/10"

                        int result = bat(
                            script: '''
                            "%DOCKER_BIN%" exec "%CONTAINER_NAME%" python -c "import urllib.request; r=urllib.request.urlopen('http://127.0.0.1:5000/health', timeout=3); print(r.status); assert r.status == 200"
                            ''',
                            returnStatus: true
                        )

                        if (result == 0) {
                            success = true

                            writeFile(
                                file: 'smoke-result.txt',
                                text: 'SMOKE TEST PASSED - HTTP 200'
                            )

                            echo 'SMOKE TEST PASSED - HTTP 200'
                            break
                        }

                        sleep(time: 2, unit: 'SECONDS')
                    }

                    if (!success) {
                        writeFile(
                            file: 'smoke-result.txt',
                            text: 'SMOKE TEST FAILED - /health did not return HTTP 200'
                        )

                        echo 'Smoke Test failed. Displaying container logs:'

                        bat(
                            script: '"%DOCKER_BIN%" logs "%CONTAINER_NAME%"',
                            returnStatus: true
                        )

                        error('Smoke Test FAILED after 10 attempts.')
                    }
                }
            }
        }
    }

    post {
        always {
            echo 'Collecting Docker logs...'

            bat(
                script: '"%DOCKER_BIN%" logs "%CONTAINER_NAME%" > container.log 2>&1',
                returnStatus: true
            )

            echo 'Archiving pipeline artifacts...'

            archiveArtifacts(
                artifacts: 'commit.txt,smoke-result.txt,container.log',
                allowEmptyArchive: true
            )

            echo 'Cleaning Docker resources...'

            bat(
                script: '''
                "%DOCKER_BIN%" rm -f "%CONTAINER_NAME%" 2>NUL
                "%DOCKER_BIN%" image rm "%IMAGE_NAME%:%BUILD_NUMBER%" 2>NUL
                exit /b 0
                ''',
                returnStatus: true
            )

            echo 'Cleanup completed.'
        }
    }
}
