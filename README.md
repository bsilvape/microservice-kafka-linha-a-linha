# microservice-kafka-linha-a-linha

Dois microsserviços Java comunicando-se de forma **assíncrona via Apache Kafka**, com cache em **Redis** e consumo da API pública do **IBGE** (estados e cidades). Projeto de estudo de arquitetura orientada a eventos.

## 🧰 Stack

- Java 8
- Spring Boot + Spring Kafka
- Spring Cloud OpenFeign (consumo da API do IBGE)
- Redis (cache)
- Apache Kafka
- Docker
- Maven (projeto multi-módulo)

## 🏗️ Arquitetura

```
ibgewrapper/   → expõe a API REST (/estados), publica requisições no Kafka
                 e devolve a resposta ao cliente
ibgeservice/   → consome os tópicos Kafka (@KafkaListener), busca os dados
                 no IBGE e responde pela fila; usa Redis como cache
docker/        → infraestrutura (Kafka, Zookeeper, Redis)
```

Fluxo: o cliente chama o **ibgewrapper** → a requisição vira uma mensagem no **Kafka** → o **ibgeservice** processa, consulta o IBGE (com cache no Redis) e responde pela fila → o wrapper devolve ao cliente.

## ▶️ Como rodar

1. Suba a infraestrutura (Kafka, Zookeeper, Redis) com os arquivos da pasta `docker/`.
2. Inicie os dois módulos:

   ```bash
   # em cada módulo
   mvn spring-boot:run
   ```

   - `ibgewrapper` → porta `8081`
   - `ibgeservice` → serviço de processamento (listener Kafka)

## 📍 Endpoints (ibgewrapper)

| Método | Rota                        | Descrição                         |
|--------|-----------------------------|-----------------------------------|
| GET    | `/estados`                  | Lista os estados                  |
| GET    | `/estados/{id}/cidades`     | Lista as cidades de um estado     |

## 💡 Objetivo

Praticar **mensageria com Kafka**, cache distribuído com Redis e integração entre microsserviços — padrão request/reply assíncrono.

---

> Projeto baseado em conteúdo do curso *Alcateia Dev*.
