// Pipeline do conversor-temperatura usando containers Docker
// Cada etapa roda em um container proprio, definido por um docker-compose.yml:
//   Build  -> docker/build/docker-compose.yml  (container conversor-build)
//   Testes -> docker/test/docker-compose.yml   (container conversor-test)
// Parametro (definido no job do Jenkins):
//   BRANCH -> branch do GitHub a ser construida
pipeline {
    agent any

    options {
        timestamps()
        ansiColor('xterm')   // interpreta os codigos de terminal que o docker compose imprime
    }

    environment {
        COMPOSE_BUILD = 'docker/build/docker-compose.yml'
        COMPOSE_TEST  = 'docker/test/docker-compose.yml'
    }

    stages {
        stage('Docker disponivel') {
            steps {
                // O Jenkins usa o Docker do host pelo socket montado em /var/run/docker.sock
                sh 'docker version --format "Docker Engine {{.Server.Version}}"'
                sh 'docker compose version'
            }
        }

        stage('Build (container)') {
            steps {
                sh 'docker compose --ansi never -f $COMPOSE_BUILD up --abort-on-container-exit --exit-code-from build'
            }
            post {
                always {
                    sh 'docker compose --ansi never -f $COMPOSE_BUILD down'
                }
            }
        }

        stage('Testes (container)') {
            steps {
                sh 'docker compose --ansi never -f $COMPOSE_TEST up --abort-on-container-exit --exit-code-from test'
            }
            post {
                always {
                    sh 'docker compose --ansi never -f $COMPOSE_TEST down'
                    junit 'target/surefire-reports/*.xml'
                }
            }
        }
    }

    post {
        success  { echo 'Build e testes OK (cada um no seu container)' }
        unstable { echo 'Build OK, mas ha testes falhando (INSTAVEL)' }
        failure  { echo 'Build FALHOU' }
    }
}
