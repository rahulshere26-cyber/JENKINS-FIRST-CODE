pipeline {

    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Downloading code from GitHub'
                checkout scm
            }
        }

        stage('Test') {
            steps {
                echo 'Testing website files'

                sh '''
                test -f index.html
                grep -q "CGOI Tech" index.html
                echo "Website test passed"
                '''
            }
        }

        stage('Build') {
            steps {
                echo 'Preparing website for deployment'

                sh '''
                mkdir -p build
                cp index.html build/
                '''
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying website to Nginx'

                sh '''
                rsync -av --delete build/ /var/www/html/
                '''

            }
        }

    }

    post {
        success {
            echo 'Website deployed successfully!'
        }

        failure {
            echo 'Pipeline failed. Check Jenkins console output.'
        }
    }
}
