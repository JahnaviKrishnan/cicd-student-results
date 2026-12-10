pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'master',
                    url: 'https://github.com/JahnaviKrishnan/cicd-student-results.git'
            }
        }

        stage('Install Dependencies') {
            steps {
                bat 'py -m pip install pytest'
            }
        }

        stage('Unit Testing') {
            steps {
                bat 'py -m pytest -v'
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
