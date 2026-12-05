// Pipeline com Docker: o BUILD e os TESTES rodam em containers separados.
//   Build -> docker-compose.build.yml (container "etapa-build")
//   Test  -> docker-compose.test.yml  (container "etapa-test")

// Funciona em Windows (bat) e Linux/macOS (sh)
def executar(String comando) {
    if (isUnix()) {
        sh comando
    } else {
        bat comando
    }
}

pipeline {
    agent any

    options {
        timestamps()
        buildDiscarder(logRotator(numToKeepStr: '20'))
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build (container)') {
            steps {
                // Sobe o container de build e termina quando ele terminar.
                // --exit-code-from: se o Maven falhar (erro de compilacao), o Jenkins falha a etapa.
                executar 'docker compose -f docker-compose.build.yml up --abort-on-container-exit --exit-code-from build'
            }
            post {
                always {
                    executar 'docker compose -f docker-compose.build.yml down'
                }
            }
        }

        stage('Test (container)') {
            steps {
                // Outro container, isolado do anterior, roda os testes
                executar 'docker compose -f docker-compose.test.yml up --abort-on-container-exit --exit-code-from test'
            }
            post {
                always {
                    executar 'docker compose -f docker-compose.test.yml down'
                    junit testResults: 'target/surefire-reports/*.xml', allowEmptyResults: true
                }
            }
        }
    }

    post {
        success { echo 'Build e testes em containers Docker concluidos com sucesso.' }
        failure { echo 'Pipeline falhou: veja a etapa que ficou vermelha.' }
    }
}
