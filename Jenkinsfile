pipeline {
    agent any

    options {
        timestamps()
    }

    stages {
        stage('Preparar ambiente') {
            steps {
                bat 'if exist reports rmdir /s /q reports'
                bat 'if exist htmlcov rmdir /s /q htmlcov'
            }
        }

        stage('Compilacao - Container Docker') {
            steps {
                bat 'docker compose -f docker/build/docker-compose.yml up --build --abort-on-container-exit --exit-code-from build'
            }
            post {
                always {
                    bat 'docker compose -f docker/build/docker-compose.yml down --remove-orphans'
                }
            }
        }

        stage('Testes - Container Docker') {
            steps {
                bat 'docker compose -f docker/test/docker-compose.yml up --build --abort-on-container-exit --exit-code-from test'
            }
            post {
                always {
                    bat 'docker compose -f docker/test/docker-compose.yml down --remove-orphans'
                }
            }
        }
    }

    post {
        always {
            junit testResults: 'reports/junit.xml', allowEmptyResults: true
            archiveArtifacts artifacts: 'reports/**, htmlcov/**', allowEmptyArchive: true
        }
    }
}
