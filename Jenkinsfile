pipeline {
    agent any

    environment {
        IMAGE_NAME = 'younesshamdada/cicd-flask-app'
    }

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
                bat 'docker build -t %IMAGE_NAME%:build-%BUILD_NUMBER% .'
            }
        }

        stage('Publication Docker Hub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-cicd-v2',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_TOKEN'
                )]) {
                    powershell '''
                        python -c "import os, subprocess, sys; user = os.environ['DOCKER_USER'].strip(); token = os.environ['DOCKER_TOKEN'].strip().encode('utf-8'); sys.exit(subprocess.run(['docker', 'login', '--username', user, '--password-stdin'], input=token).returncode)"
                        if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }

                        docker push "${env:IMAGE_NAME}:build-${env:BUILD_NUMBER}"
                        exit $LASTEXITCODE
                    '''
                }
            }
        }

        stage('Deploiement Minikube') {
            steps {
                powershell '''
                    $image = "${env:IMAGE_NAME}:build-${env:BUILD_NUMBER}"

                    $deployment = kubectl --context=minikube set image -f kubernetes/deployment.yaml "flask=$image" --local -o yaml
                    if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }

                    $deployment | kubectl --context=minikube apply -f -
                    if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }

                    kubectl --context=minikube apply -f kubernetes/service.yaml
                    if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }

                    kubectl --context=minikube rollout status deployment/cicd-app --timeout=180s
                    exit $LASTEXITCODE
                '''
            }
        }
    }
}
