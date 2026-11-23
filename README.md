# 📈 Tickstream

Feed de cotações em tempo real. Ticks chegam via **RabbitMQ** e são distribuídos para os clientes por **WebSocket**.

![Java](https://img.shields.io/badge/Java-21-orange)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.0-brightgreen)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-4-ff6600)
![Status](https://img.shields.io/badge/status-em%20desenvolvimento-yellow)

## Objetivo

Construir um serviço de streaming de cotações com foco em arquitetura limpa, SOLID e design de sistemas escaláveis.

## Arquitetura (visão geral)

```mermaid
flowchart LR
    P[Produtor de ticks] -->|AMQP| R[(RabbitMQ)]
    R --> C[Consumer]
    C --> S[Service]
    S --> W[WebSocket Handler]
    W --> A[Clientes]
```

## Estrutura de pacotes

| Pacote | Responsabilidade |
|---|---|
| `config` | Configurações e beans de infraestrutura |
| `domain` | Modelos e regras de negócio puras |
| `service` | Casos de uso |
| `messaging` | Consumo de mensagens (RabbitMQ) |
| `websocket` | Distribuição em tempo real |
| `controller` | Endpoints REST |
| `exception` | Exceções e tratamento global |

## Stack

Java 21 · Spring Boot 4 · Spring AMQP · Spring WebSocket · Actuator · Docker Compose · Maven

## Como executar

Pré-requisitos: JDK 21 e Docker.

```bash
git clone https://github.com/nevvesdev/tickstream.git
cd tickstream
./mvnw spring-boot:run
```

O RabbitMQ sobe automaticamente via `compose.yaml`.

- Painel RabbitMQ: http://localhost:15672 (`guest` / `guest`)
- Health: http://localhost:8080/actuator/health

## Testes

```bash
./mvnw clean verify
```

## Roadmap

- [x] Fase 0: scaffold
- [ ] Fase 1: modelo de domínio (`Tick`)
- [ ] Fase 2: consumo de ticks via RabbitMQ
- [ ] Fase 3: distribuição via WebSocket
- [ ] Fase 4: testes de integração com Testcontainers
- [ ] Fase 5: observabilidade e containerização

## Desenvolvido por

João Victor · [GitHub](https://github.com/nevvesdev) · [LinkedIn](https://www.linkedin.com/in/nevvesdev/)

## Licença

Distribuído sob a licença MIT. Veja o arquivo [LICENSE](LICENSE).
