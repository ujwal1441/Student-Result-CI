pipeline {
    agent any

    environment {
        // Ensures Jenkins finds Homebrew and system Python on Apple Silicon & Intel Macs
        PATH = "/opt/homebrew/bin:/usr/local/bin:/usr/bin:/bin:${env.PATH}"
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/ujwal1441/Student-Result-CI.git'
            }
        }

        stage('Install Dependencies') {
            steps {
                sh 'python3 -m pip install pytest --break-system-packages'
            }
        }

        stage('Unit Testing') {
            steps {
                sh 'python3 -m pytest -v'
            }
        }
    }

    post {
        success {
            echo 'All unit tests passed successfully!'
        }
        failure {
            echo 'Unit testing failed. Please fix the errors.'
        }
    }
}
