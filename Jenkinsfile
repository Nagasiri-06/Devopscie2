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
                }
            }
        }
    }
    post {
        success {
            echo 'Build and SonarQube analysis completed!'
        }
        failure {
            echo 'Pipeline failed. Check Console Output.'
        }
    }
}
