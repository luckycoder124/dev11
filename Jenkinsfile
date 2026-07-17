pipeline {
    agent any

    environment {
        PYTHONUNBUFFERED = '1'
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out repository from GitHub...'
                checkout scm
            }
        }

        stage('Install Dependencies') {
            steps {
                echo 'Installing Flask dependencies...'
                sh 'python -m pip install --upgrade pip'
                sh 'pip install -r requirements.txt'
            }
        }

        stage('Validate') {
            steps {
                echo 'Validating Python syntax...'
                sh 'python -m compileall .'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Starting Flask app...'
                sh 'nohup python demo.py > app.log 2>&1 &' 
            }
        }
    }

    post {
        always {
            echo 'Pipeline finished.'
        }
    }
}
