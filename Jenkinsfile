
pipeline {
    agent any

    stages {

        stage('Source Code Checkout') {
            steps {
                echo 'Source code has been checked out from GitHub'
                bat 'dir'
                bat 'dir cicd-demo'
            }
        }

        stage('Install Dependencies') {
            steps {
                dir('cicd-demo') {
                    bat 'npm install'
                }
            }
        }

        stage('Build') {
            steps {
                dir('cicd-demo') {
                    bat 'npm run build'
                }
            }
        }

        stage('Testing') {
            steps {
                dir('cicd-demo') {
                    bat 'npm test'
                }
            }
        }

        stage('Quality Check') {
            steps {
                dir('cicd-demo') {
                    bat 'npm run lint'
                }
            }
        }

        stage('Packaging') {
            steps {
                echo 'Archiving application source files'
                archiveArtifacts artifacts: 'cicd-demo/**',
                    excludes: 'cicd-demo/node_modules/**',
                    fingerprint: true
            }
        }

        stage('Deployment') {
            steps {
                echo 'Deployment stage reached successfully'
                echo 'Application build and validation completed'
            }
        }
    }

    post {
        success {
            echo 'Group2 Jenkins CI pipeline completed successfully'
        }

        failure {
            echo 'Pipeline failed. Check the console output'
        }
    }
}
