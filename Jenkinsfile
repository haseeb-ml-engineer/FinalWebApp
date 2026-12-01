pipeline {
    agent any

    stages {
        stage('Source Code Checkout') {
            steps {
                echo 'Checking out source code from GitHub...'
            }
        }
        stage('Build') {
            steps {
                echo 'Building web application...'
                bat 'if not exist dist mkdir dist && copy index.html dist\\'
            }
        }
        stage('Testing') {
            steps {
                echo 'Running automated verification test...'
                bat 'findstr "Jenkins CI/CD Web App" dist\\index.html'
            }
        }
        stage('Quality Check') {
            steps {
                echo 'Checking HTML structure quality...'
                bat 'findstr "</html>" dist\\index.html'
            }
        }
        stage('Packaging') {
            steps {
                echo 'Packaging web application artifact...'
                bat 'powershell Compress-Archive -Path dist\\* -DestinationPath app-package.zip -Force'
            }
        }
        stage('Deployment') {
            steps {
                echo 'Deploying application to local web server directory...'
                bat 'if not exist C:\\JenkinsDeploy mkdir C:\\JenkinsDeploy && copy /Y dist\\index.html C:\\JenkinsDeploy\\index.html'
            }
        }
    }

    post {
        success {
            echo 'Web application successfully deployed to C:\\JenkinsDeploy\\index.html!'
        }
    }
}
