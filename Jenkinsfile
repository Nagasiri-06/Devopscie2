pipeline {
    agent any

    stages {
        stage('SCM Synchronization') {
            steps {
                echo 'Fetching source code from GitHub'
                checkout scm
            }
        }
        stage('Static Verification') {
            steps {
                echo 'Validating Maven project'
                bat 'mvn validate'
            }
        }
        stage('Compilation & Automated Testing') {
            steps {
                echo 'Compiling and executing JUnit tests'
                bat 'mvn clean package'
            }
        }
        stage('SonarQube Analysis') {
            steps {
                echo 'Starting SonarQube analysis'
                withCredentials([string(credentialsId: 'sonarqube-token', variable: 'SONAR_TOKEN')]) {
                    bat 'mvn sonar:sonar -Dsonar.host.url=http://localhost:9000 -Dsonar.token=%SONAR_TOKEN%'
                    powershell '''
                        Start-Sleep -Seconds 5
                        $pair = "$($env:SONAR_TOKEN):"
                        $bytes = [System.Text.Encoding]::ASCII.GetBytes($pair)
                        $base64 = [System.Convert]::ToBase64String($bytes)
                        $res = Invoke-RestMethod -Uri "http://localhost:9000/api/qualitygates/project_status?projectKey=simple-calculator" -Headers @{ Authorization = "Basic $base64" }
                        Write-Host "SonarQube Quality Gate Status: $($res.projectStatus.status)"
                        if ($res.projectStatus.status -ne "OK") {
                            Write-Error "Quality Gate Failed!"
                            exit 1
                        }
                    '''
                }
            }
        }
    }
    post {
        success {
            echo 'Build and SonarQube Quality Gate PASSED!'
        }
        failure {
            echo 'Pipeline FAILED due to build error or SonarQube Quality Gate failure.'
        }
    }
}
