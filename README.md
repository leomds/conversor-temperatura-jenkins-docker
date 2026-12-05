# conversor-temperatura: Jenkins + Docker

Terceira atividade prática de Gerência de Configuração: adaptar o pipeline do Jenkins para que
**o build rode em um container Docker e os testes em outro container**, cada etapa isolada da outra.

Esta é a evolução do repositório da atividade anterior
([conversor-temperatura-jenkins](https://github.com/leomds/conversor-temperatura-jenkins)),
onde o Maven ficava instalado dentro da imagem do Jenkins.

## O projeto
`src/main/java/br/ufam/gcs/ConversorTemperatura.java` tem dois métodos:

| Método | Fórmula |
|---|---|
| `celsiusParaFahrenheit(double c)` | F = C × 9/5 + 32 |
| `fahrenheitParaCelsius(double f)` | C = (F − 32) × 5/9 |

Casos de teste (JUnit 5) em `src/test/java/br/ufam/gcs/ConversorTemperaturaTest.java`:
0 °C → 32 °F, 100 °C → 212 °F, 32 °F → 0 °C, 98,6 °F → 37 °C e −40 °F → −40 °C.

## Como o pipeline ficou

```
Jenkins (container jenkins-local, com docker CLI + compose)
   │  /var/run/docker.sock  (usa o Docker do host)
   ├── Build  → docker compose -f docker/build/docker-compose.yml up  → container conversor-build (mvn clean compile)
   └── Testes → docker compose -f docker/test/docker-compose.yml  up  → container conversor-test  (mvn test)
```

| Arquivo | Papel |
|---|---|
| `jenkins/Dockerfile` | Jenkins LTS + `docker-ce-cli` + `docker-compose-plugin` (sem Maven) |
| `jenkins/docker-compose.yml` | sobe o Jenkins montando o `docker.sock` do host |
| `docker/build/docker-compose.yml` | etapa de build: container Maven que compila |
| `docker/test/docker-compose.yml` | etapa de testes: outro container Maven que roda o JUnit |
| `Jenkinsfile` | estágios `Docker disponivel`, `Build (container)` e `Testes (container)` |

Os containers de build e de teste compartilham só o **workspace do job**, que fica no volume
`jenkins_jenkins_home`. O build deixa as classes compiladas em `target/` e o container de teste
usa essas classes. Os dois rodam como usuário `1000` (o mesmo do Jenkins), para os arquivos
gerados continuarem pertencendo ao Jenkins.

## Branches dos cenários
| Branch | Cenário |
|---|---|
| `main` | 1: tudo certo, build e testes com sucesso |
| `cenario2-erro-compilacao` | 2: falta um `;` em `ConversorTemperatura.java` ⇒ o build falha na compilação |

## Subindo o Jenkins local
```bash
cd jenkins
echo "JENKINS_ADMIN_PASSWORD=<sua-senha>" > .env
echo "DOCKER_GID=$(getent group docker | cut -d: -f3)" >> .env
docker compose up -d --build   # http://localhost:8080 (usuário admin)
```
