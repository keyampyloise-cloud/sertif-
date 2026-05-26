pipeline {
    agent any
    stages {
        stage('1. Build et Compilation') {
            steps {
                echo 'Compilation de l application Agricam...'
            }
        }
        stage('2. Securite DevSecOps') {
            steps {
                echo 'Scan des vulnerabilites avec Trivy...'
            }
        }
        stage('3. Deploiement Staging') {
            steps {
                echo 'Deploiement automatique sur le VLAN 30 (AWS)...'
            }
        }
    }
}