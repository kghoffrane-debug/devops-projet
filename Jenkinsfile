
pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
    }

    environment {
        IMAGE_NAME = "quiz-devops-dev"
        CONTAINER_NAME = "quiz-devops-dev-${BUILD_NUMBER}"
        APP_PORT = "5001"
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
            bat '"C:\\Users\\HP\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" --version'
            bat '"C:\\Users\\HP\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" info'
            }
        }        

        stage('Build Docker Image') {
            steps {
                bat '"C:\\Users\\HP\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" build -t %IMAGE_NAME%:%BUILD_NUMBER% .'
            }
        }

        stage('Run Container') {
            steps {
                bat '''
                "C:\\Users\\HP\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" rm -f %CONTAINER_NAME% 2>NUL
                "C:\\Users\\HP\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" run -d --name %CONTAINER_NAME% -p %APP_PORT%:5000 %IMAGE_NAME%:%BUILD_NUMBER%
                '''
            }
        }

        

stage('Smoke Test') {
    steps {
        script {
            def containerName = "quiz-devops-dev-${BUILD_NUMBER}"
            def success = false

            for (int i = 0; i < 10; i++) {
                def result = bat(
                    script: """
                    "C:\\Users\\HP\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" exec ${containerName} python -c "import urllib.request; print(urllib.request.urlopen('http://127.0.0.1:5000/health', timeout=3).status"
                    """,
                    returnStatus: true
                )

                if (result == 0) {
                    success = true
                    writeFile file: 'smoke-result.txt',
                              text: 'SMOKE TEST PASSED (HTTP 200)'
                    echo 'SMOKE TEST PASSED (HTTP 200)'
                    break
                }

                sleep 2
            }

            if (!success) {
                writeFile file: 'smoke-result.txt',
                          text: 'SMOKE TEST FAILED'
                error('Smoke Test failed: /health check failed.')
            }
        }
    }
}



        stage('Archive Artifacts') {
            steps {
                bat '"C:\\Users\\HP\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" logs %CONTAINER_NAME% > container.log 2>&1'
                archiveArtifacts artifacts: 'commit.txt,smoke-result.txt,container.log', allowEmptyArchive: true
            }
        }
    }

        post {
            always {
                bat '''
                "C:\\Users\\HP\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" rm -f %CONTAINER_NAME% 2>NUL
                "C:\\Users\\HP\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" image rm %IMAGE_NAME%:%BUILD_NUMBER% 2>NUL
                exit /b 0
                '''
            }
        }
}
