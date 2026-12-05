
pipeline {
    agent any

    stages {

        stage('Setup') {
            steps {
                sh '''
                    python3 -m venv venv
                    venv/bin/pip install --upgrade pip
                    venv/bin/pip install -r requirements.txt
                '''
            }
        }

        stage('Tests unitaires - Pytest') {
            steps {
                sh 'venv/bin/pytest tests/ -v'
            }
        }

        stage('SAST - Bandit') {
            steps {
                sh '''
                    venv/bin/bandit -r src/ -ll \
                    -f json -o bandit-report.json
                '''
            }
        }

        stage('Secrets Scan - Gitleaks') {
            steps {
                sh '''
                    docker run --rm \
                    -v "$WORKSPACE:/repo" \
                    zricethezav/gitleaks:latest \
                    detect -s /repo -v \
                    --report-format json \
                    --report-path /repo/gitleaks-report.json
                '''
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t mon_app:latest .'
            }
        }

        stage('SCA - Trivy') {
            steps {
                sh '''
                    trivy image \
                    --format table \
                    --output trivy-report.txt \
                    --exit-code 0 \
                    mon_app:latest
                '''
            }
        }

        stage('DAST - OWASP ZAP') {
            steps {
                sh '''
                    mkdir -p "$WORKSPACE/zap-output"
                    chmod 777 "$WORKSPACE/zap-output"

                    venv/bin/python src/app.py > app.log 2>&1 &
                    APP_PID=$!

                    trap 'kill $APP_PID 2>/dev/null || true' EXIT

                    python3 -c "
import time
import urllib.request

for i in range(30):
    try:
        urllib.request.urlopen(
            'http://127.0.0.1:5000', timeout=2
        )
        print('Application Flask disponible')
        break
    except Exception:
        time.sleep(1)
else:
    raise SystemExit('Application Flask non disponible')
"

                    docker run --rm \
                    --network host \
                    -v "$WORKSPACE/zap-output:/zap/wrk/:rw" \
                    ghcr.io/zaproxy/zaproxy:stable \
                    zap-baseline.py \
                    -t http://127.0.0.1:5000 \
                    -r zap-report.html \
                    -I

                    test -s "$WORKSPACE/zap-output/zap-report.html"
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
        always {
            archiveArtifacts(
                artifacts: 'bandit-report.json,gitleaks-report.json,trivy-report.txt,zap-output/zap-report.html',
                allowEmptyArchive: true
            )

            echo 'Rapports de sécurité archivés.'
        }

        success {
            echo 'Pipeline DevSecOps réussi !'
        }

        failure {
            echo 'Pipeline échoué : vérifier Console Output.'
        }
    }
}
