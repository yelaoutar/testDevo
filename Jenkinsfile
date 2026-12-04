pipeline {
    agent any

    stages {

        stage('Clonage') {
            steps {
                checkout scm
            }
        }

        stage('Setup') {
            steps {
                sh '''
                    python3 -m venv venv
                    venv/bin/pip install -r requirements.txt
                '''
            }
        }

        stage('Tests unitaires') {
            steps {
                sh 'venv/bin/python -m pytest tests/'
            }
        }

        stage('SAST - Bandit') {
            steps {
                sh 'venv/bin/bandit -r src/ -ll'
            }
        }

        stage('Secrets Scan - Gitleaks') {
            steps {
                sh '''
                    docker run --rm \
                    --volumes-from jenkins \
                    ghcr.io/gitleaks/gitleaks:latest \
                    git "$WORKSPACE" --verbose
                '''
            }
        }

        stage('Docker Build + Scan') {
            steps {
                sh '''
                    docker build -t mon_app:latest .

                    docker run --rm \
                    -v /var/run/docker.sock:/var/run/docker.sock \
                    -v trivy_cache:/root/.cache/ \
                    aquasec/trivy image mon_app:latest
                '''
            }
        }

        stage('DAST - OWASP ZAP') {
            steps {
                sh '''
                    docker rm -f mon_app_ci || true

                    docker network create devsecops || true

                    docker run -d \
                    --network devsecops \
                    --name mon_app_ci mon_app:latest

                    sleep 5

                    docker run --rm \
                    --network devsecops \
                    ghcr.io/zaproxy/zaproxy:stable \
                    zap-baseline.py \
                    -t http://mon_app_ci:5000 -I
                '''
            }
        }

        stage('Clean') {
            steps {
                sh 'rm -rf venv'
            }
        }
    }

    post {
        success {
            echo 'Pipeline DevSecOps réussi'
        }

        failure {
            echo 'Pipeline échoué'
        }

        always {
            sh 'docker rm -f mon_app_ci || true'
            sh 'rm -rf venv'
        }
    }
}