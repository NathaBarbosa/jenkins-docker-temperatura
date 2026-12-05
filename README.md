# Conversor de Temperatura: Jenkins com Docker

Projeto Java 17 (Maven) com dois métodos (F para C e C para F) e 7 testes JUnit 5.

O pipeline do Jenkins roda em dois containers Docker isolados:

| Etapa | Arquivo | Container | Comando |
|---|---|---|---|
| Build | `docker-compose.build.yml` | `etapa-build` | `mvn clean test-compile` |
| Test | `docker-compose.test.yml` | `etapa-test` | `mvn surefire:test` |

Os dois compartilham só a pasta do projeto (a pasta `target/` com o que o build compilou) e o cache do Maven.
