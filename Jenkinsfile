pipeline {
    agent any

    tools {
        nodejs "NodeJS"
    }

    stages {
        stage('Build') {
            steps {
                echo 'Building Temperature Converter Project...'
                sh 'npm install'
            }
        }

        stage('Test') {
            steps {
                echo 'Running Tests...'
                sh 'npm test'
            }
        }

        stage('Success') {
            steps {
                echo '✅ All tests passed! by sakeena'
            }
        }
    }
}
