pipeline {
  agent any
  stages {
    stage('Clonage') {
      steps {
        git branch: 'main', credentialsId: 'github-token', url: 'https://github.com/hafsaelkabili/mon-projet.git'
      }
    }
    stage('Setup') {
      steps {
        sh '''
          python3 -m venv venv
          venv/bin/pip install --upgrade pip
          venv/bin/pip install -r requirements.txt
        '''
      }
    }
    stage('Tests unitaires') {
      steps { sh 'venv/bin/pytest tests/' }
    }
    stage('SAST - Bandit') {
      steps { sh 'venv/bin/bandit -r src/ -ll' }
    }
    stage('Secrets Scan - Gitleaks') {
      steps {
        sh 'docker run --rm -v $(pwd):/repo zricethezav/gitleaks:latest detect -s /repo -v'
      }
    }
    stage('Docker Build + Scan') {
      steps {
        sh '''
          docker build -t mon_app:latest .
          trivy image mon_app:latest
        '''
      }
    }
    stage('DAST - OWASP ZAP') {
      steps {
        sh '''
          venv/bin/python src/app.py &
          sleep 5
          docker run --rm --network host ghcr.io/zaproxy/zaproxy:stable zap-baseline.py -t http://localhost:5000 || true
          pkill -f src/app.py || true
        '''
      }
    }
    stage('Clean') {
      steps { sh 'rm -rf venv' }
    }
  }
  post {
    success { echo "Pipeline DevSecOps réussi" }
    failure { echo "Pipeline échoué - faille détectée" }
  }
}
