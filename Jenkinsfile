pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Stage 1: Build - Compiling and packaging the application source code.'
                echo 'Tool used: Apache Maven'
            }
        }

        stage('Unit and Integration Tests') {
            steps {
                echo 'Stage 2: Unit and Integration Tests - Running unit tests to verify individual functions and integration tests to ensure components work together.'
                echo 'Tools used: JUnit (Unit Testing) and Selenium (Integration Testing)'
            }
        }

        stage('Code Analysis') {
            steps {
                echo 'Stage 3: Code Analysis - Analysing source code quality and ensuring adherence to industry coding standards.'
                echo 'Tool used: SonarQube'
            }
        }

        stage('Security Scan') {
            steps {
                echo 'Stage 4: Security Scan - Scanning codebase and dependencies for known security vulnerabilities.'
                echo 'Tool used: OWASP Dependency-Check (or Snyk)'
            }
        }

        stage('Deploy to Staging') {
            steps {
                echo 'Stage 5: Deploy to Staging - Deploying the packaged application to a staging environment.'
                echo 'Tool used: AWS EC2'
            }
        }

        stage('Integration Tests on Staging') {
            steps {
                echo 'Stage 6: Integration Tests on Staging - Executing end-to-end integration tests in a production-like staging environment.'
                echo 'Tool used: Postman / Newman'
            }
        }

        stage('Deploy to Production') {
            steps {
                echo 'Stage 7: Deploy to Production - Deploying the verified application build to the live production server.'
                echo 'Tool used: AWS EC2'
            }
        }
    }
}