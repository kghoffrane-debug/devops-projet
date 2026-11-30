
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
                bat '''
                powershell -NoProfile -ExecutionPolicy Bypass -Command "$ok=$false; for($i=0;$i -lt 30;$i++){ try { $r=Invoke-WebRequest -Uri 'http://localhost:%APP_PORT%/health' -TimeoutSec 3; if($r.StatusCode -eq 200){$ok=$true; 'Health check OK (HTTP 200)' | Out-File -FilePath smoke-result.txt; break } } catch { Start-Sleep -Seconds 2 } }; if(-not $ok){ 'Health check FAILED' | Out-File -FilePath smoke-result.txt; exit 1 }"
                '''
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
