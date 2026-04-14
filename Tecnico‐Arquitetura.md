# Arquitetura do sistema

**Última atualização:** 10/04/2026  
**Responsável:** André Vinícius

---

## Visão geral

O RentHub adota uma arquitetura de **microserviços**, onde cada responsabilidade de negócio é isolada em um serviço independente. Os serviços se comunicam de duas formas: de forma **síncrona** via HTTP/REST para operações que exigem resposta imediata, e de forma **assíncrona** via mensageria (RabbitMQ) para eventos que não precisam de resposta imediata.

---

## Diagrama de serviços

```
Frontend (React / Next.js)
        |
        ▼
   API Gateway          ← ponto único de entrada, valida JWT
        |
   ┌────┴──────────────────────────────────────────────────────┐
   ▼         ▼          ▼          ▼        ▼         ▼        ▼
User      Item       Rental    Contract  Payment   Review  Notification
Service   Service    Service   Service   Service   Service  Service
  |          |          |          |        |
PostgreSQL PostgreSQL PostgreSQL PostgreSQL PostgreSQL PostgreSQL
           + Redis               + S3
                        |                   |                   |
                        └───────────────────┘───────────────────┘
                                            |
                                        RabbitMQ
                                 (mensageria assíncrona)
```
---

## Serviços

### API Gateway

| Atributo | Valor |
|----------|-------|
| Linguagem | Java |
| Framework | Spring Cloud Gateway |
| Banco de dados | Nenhum |
| Porta padrão | 8080 |

Responsabilidades: roteamento de requisições para os serviços internos, validação de tokens JWT, rate limiting.

---

### User service

| Atributo | Valor |
|----------|-------|
| Linguagem | Java |
| Framework | Spring Boot |
| Banco de dados | PostgreSQL |
| Porta padrão | 8081 |

Responsabilidades: cadastro de usuários, validação de CPF (formato e dígitos verificadores), confirmação de e-mail, login com geração de JWT, gestão de perfil.

---

### Item service

| Atributo | Valor |
|----------|-------|
| Linguagem | Java |
| Framework | Spring Boot |
| Banco de dados | PostgreSQL + Redis (cache) |
| Porta padrão | 8082 |

Responsabilidades: cadastro e edição de itens, upload de fotos, busca por categoria e disponibilidade. Redis é usado para cache de resultados de busca frequentes, reduzindo a carga no PostgreSQL.

---

### Rental service

| Atributo | Valor |
|----------|-------|
| Linguagem | Java |
| Framework | Spring Boot |
| Banco de dados | PostgreSQL |
| Porta padrão | 8083 |

Responsabilidades: criação e gestão de reservas, controle do ciclo de vida da locação (solicitada → aprovada → em andamento → encerrada), publicação de eventos no RabbitMQ ao mudar de estado.

---

### Contract service

| Atributo | Valor |
|----------|-------|
| Linguagem | Python |
| Framework | FastAPI |
| Banco de dados | PostgreSQL + armazenamento de arquivos (S3 ou equivalente) |
| Porta padrão | 8084 |

Responsabilidades: geração de PDF do contrato com os dados da locação, registro de aceite digital com timestamp, armazenamento e recuperação do PDF assinado.

> **Por que Python?** Bibliotecas de geração de PDF em Python (ReportLab, WeasyPrint) são significativamente mais simples do que as equivalentes em Java. Como o serviço se comunica via HTTP, a linguagem interna não impacta os demais serviços.

---

### Payment service

| Atributo | Valor |
|----------|-------|
| Linguagem | Java |
| Framework | Spring Boot |
| Banco de dados | PostgreSQL |
| Porta padrão | 8085 |

Responsabilidades: simulação do fluxo de custódia — registra o pagamento, mantém o status (em custódia / liberado / cancelado) e libera o valor ao locador mediante confirmação de devolução. Todas as operações são registradas como eventos imutáveis para auditoria.

> **Nota:** o pagamento é simulado — nenhum valor real é movimentado. O foco está na lógica de custódia e no histórico de transações.

---

### Review service

| Atributo | Valor |
|----------|-------|
| Linguagem | Java |
| Framework | Spring Boot |
| Banco de dados | PostgreSQL |
| Porta padrão | 8086 |

Responsabilidades: registro de avaliações pós-locação, cálculo de média de avaliações por usuário, bloqueio de avaliações para locações ainda não encerradas.

---

### Notification service

| Atributo | Valor |
|----------|-------|
| Linguagem | Node.js |
| Framework | Express |
| Banco de dados | Nenhum |
| Porta padrão | 8087 |

Responsabilidades: consumir eventos do RabbitMQ e disparar e-mails transacionais — confirmação de cadastro, aprovação de reserva, lembrete de devolução, avaliação disponível.

> **Por que Node.js?** O serviço realiza apenas I/O assíncrono leve: consome uma fila e chama uma API de e-mail. Node é adequado e mais rápido de implementar para esse perfil do que um Spring Boot completo.

---

## Infraestrutura

### RabbitMQ — mensageria assíncrona

Usado para comunicação entre serviços que não precisam de resposta imediata. Evita acoplamento direto e impede falhas em cascata.

Exemplos de eventos publicados:

| Evento | Publicado por | Consumido por |
|--------|---------------|---------------|
| `rental.approved` | Rental service | Notification service, Payment service |
| `rental.completed` | Rental service | Review service, Payment service |
| `user.registered` | User service | Notification service |
| `contract.signed` | Contract service | Rental service |

### Redis — cache

Usado pelo Item service para armazenar resultados de buscas frequentes. TTL de 5 minutos por entrada.

### Docker Compose — orquestração local

Todos os serviços sobem localmente com um único `docker-compose up`. Cada serviço tem seu próprio container. O arquivo `docker-compose.yml` está na raiz do repositório.

> Kubernetes foi avaliado e descartado para o MVP. Ver [ADR-002](Tecnico-ADR#adr-002).

---

## Diagrama de classes
[Diagramas de Classes](https://github.com/AndreVinnis/RentHub/wiki/Tecnico%E2%80%90Diagramas%E2%80%90Classes)

---

## Resumo tecnológico

| Serviço | Linguagem | Framework | Banco |
|---------|-----------|-----------|-------|
| API Gateway | Java | Spring Cloud Gateway | — |
| User service | Java | Spring Boot | PostgreSQL |
| Item service | Java | Spring Boot | PostgreSQL + Redis |
| Rental service | Java | Spring Boot | PostgreSQL |
| Contract service | Python | FastAPI | PostgreSQL + S3 |
| Payment service | Java | Spring Boot | PostgreSQL |
| Review service | Java | Spring Boot | PostgreSQL |
| Notification service | Node.js | Express | — |
| Mensageria | — | RabbitMQ | — |

---

## Histórico de revisões

| Data | Alteração | Autor |
|------|-----------|-------|
| 10/04/2026 | Versão inicial criada | André Vinícius |
