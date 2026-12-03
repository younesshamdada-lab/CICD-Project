pipeline {
    agent any

    stages {
        stage('Tests Flask') {
            steps {
                bat 'python -m venv .venv'
                bat '.venv\\Scripts\\python.exe -m pip install -r requirements.txt'
                bat '.venv\\Scripts\\python.exe -m pytest -v'
            }
        }

        stage('Construction Docker') {
            steps {
                bat 'docker build -t cicd-flask-app:build-%BUILD_NUMBER% .'
            }
        }
    }
}
