pipeline {
    agent any

    options {
        disableConcurrentBuilds()
    }

    // Synchronisation : redéploie après un build réussi du backend ou du frontend
    triggers {
        upstream(
            upstreamProjects: 'java-maven/release,frontend-repo/main',
            threshold: hudson.model.Result.SUCCESS
        )
    }

    environment {
        // Credential Jenkins de type "Secret text"
        POSTGRES_PASSWORD = credentials('postgres-password')
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Pull Images') {
            steps {
                sh 'docker compose pull'
            }
        }

        stage('Deploy') {
            steps {
                sh 'docker compose up -d'
                // Le backend se termine tout seul : on attend seulement les services permanents
                sh 'docker compose up -d --wait --wait-timeout 90 frontend db'
            }
        }

        stage('Verify') {
            steps {
                sh 'docker compose ps -a'
                sh 'docker compose logs backend'
                sh 'test "$(docker wait backend)" = "0"'
            }
        }
    }
}
