# Decisões de design (ADR)

**Última atualização:** 10/04/2026  
**Responsável:** André Vinícius

---

## O que é um ADR?

Um Architecture Decision Record (ADR) documenta uma decisão arquitetural importante: o contexto que levou à decisão, as alternativas consideradas, a escolha feita e suas consequências. O objetivo é que qualquer membro do time — agora ou no futuro — entenda **por que** o sistema foi construído desta forma, não apenas **como**.

---

## ADR-001 — Arquitetura de microserviços

**Status:** aceito  
**Data:** 10/04/2026

### Contexto

O RentHub precisa gerenciar domínios de negócio distintos: usuários, itens, reservas, contratos, pagamentos, avaliações e notificações. Era necessário decidir entre uma arquitetura monolítica e uma de microserviços.

### Alternativas consideradas

**Monólito:** uma única aplicação Spring Boot com todos os domínios internos. Mais simples de desenvolver e operar, sem overhead de comunicação entre serviços. Adequado para times pequenos e projetos em fase inicial.

**Microserviços:** cada domínio de negócio isolado em um serviço independente com seu próprio banco de dados. Mais complexo operacionalmente, mas com melhor separação de responsabilidades, possibilidade de usar tecnologias diferentes por serviço e maior aderência ao mercado.

### Decisão

Adotar arquitetura de **microserviços**.

### Justificativa

Apesar do overhead operacional ser maior, a escolha foi motivada pelo contexto de portfólio: demonstrar conhecimento de arquitetura distribuída é um diferencial relevante. A complexidade adicional é gerenciada com Docker Compose localmente e com serviços bem delimitados por domínio.

### Consequências

- Cada serviço pode evoluir e ser deployado de forma independente.
- Falhas são isoladas — um serviço fora do ar não derruba os demais.
- A comunicação entre serviços adiciona latência e pontos de falha que precisam ser tratados.
- O time precisa manter múltiplos projetos e pipelines de CI.

---

## ADR-002 — Docker Compose em vez de Kubernetes

**Status:** aceito  
**Data:** 10/04/2026

### Contexto

Com a adoção de microserviços, foi necessário escolher uma ferramenta de orquestração de containers para o ambiente de desenvolvimento local.

### Alternativas consideradas

**Kubernetes (K8s):** padrão de mercado para orquestração em produção. Oferece escalabilidade, self-healing e deploys sofisticados. Curva de aprendizado alta e overhead significativo para desenvolvimento local.

**Docker Compose:** ferramenta simples para definir e subir múltiplos containers localmente. Não é adequado para produção em escala, mas cobre o desenvolvimento local e demonstrações com zero configuração adicional.

### Decisão

Usar **Docker Compose** para o ambiente local de desenvolvimento e demonstração do MVP.

### Justificativa

O time tem poucos membros e recursos limitados. Kubernetes exigiria tempo significativo de configuração que não agrega valor direto ao produto neste momento. Docker Compose permite subir todos os 8 serviços com um único comando, o que é suficiente para o escopo atual. Pode ser mudado futuramente caso se mostre necessário.

### Consequências

- Ambiente local simples e reproduzível com `docker-compose up`.
- Migração para Kubernetes é possível no futuro sem alterar o código dos serviços.
- Sem auto-scaling ou self-healing no ambiente atual.

---

## ADR-003 — Python para o Contract service

**Status:** aceito  
**Data:** 10/04/2026

### Contexto

O Contract service precisa gerar PDFs formatados com os dados da locação. A base do projeto é Java, mas foi avaliado se outra linguagem seria mais adequada para este serviço específico.

### Alternativas consideradas

**Java com iText ou Apache PDFBox:** bibliotecas Java para geração de PDF. Funcionais, mas com API verbosa e curva de aprendizado alta para formatação de documentos complexos.

**Python com FastAPI e ReportLab/WeasyPrint:** bibliotecas Python para geração de PDF a partir de templates HTML ou definições programáticas. API mais simples e resultados equivalentes com menos código.

### Decisão

Usar **Python com FastAPI** no Contract service.

### Justificativa

A geração de PDF é a responsabilidade central deste serviço. Python oferece ferramentas superiores para essa tarefa com menos esforço. Como o serviço se comunica com os demais via HTTP, a linguagem interna é transparente para o restante do sistema. A decisão também expõe o time a uma segunda linguagem, enriquecendo o portfólio.

### Consequências

- Geração de PDF mais simples e com menos código.
- O time precisa manter proficiência em Python além de Java.
- O serviço tem seu próprio ambiente Python isolado no container Docker.

---

## ADR-004 — RabbitMQ para comunicação assíncrona

**Status:** aceito  
**Data:** 10/04/2026

### Contexto

Alguns eventos do sistema — como aprovação de reserva ou encerramento de locação — precisam disparar ações em múltiplos serviços sem que o serviço publicador precise aguardar as respostas.

### Alternativas consideradas

**Chamadas HTTP síncronas entre serviços:** simples de implementar, mas cria acoplamento direto. Se o Notification service estiver fora do ar quando uma reserva for aprovada, o Rental service falharia junto.

**RabbitMQ:** message broker que desacopla publicadores de consumidores. O Rental service publica um evento e segue seu fluxo — o Notification service consome quando estiver disponível.

**Apache Kafka:** mais robusto e escalável que RabbitMQ, mas com configuração e operação mais complexas. Adequado para volumes muito maiores de eventos.

### Decisão

Usar **RabbitMQ** para comunicação assíncrona entre serviços.

### Justificativa

RabbitMQ resolve o problema de desacoplamento com configuração simples, tem imagem Docker oficial e documentação acessível. Kafka seria over-engineering para o volume de eventos do MVP.

### Consequências

- Serviços ficam desacoplados — falha em um não afeta os demais para operações assíncronas.
- Eventos podem ser perdidos se o RabbitMQ estiver fora do ar sem persistência configurada — aceitável para o MVP.
- A equipe precisa entender o modelo de filas e exchanges do RabbitMQ.

---

## Histórico de revisões

| Data | Alteração | Autor |
|------|-----------|-------|
| 10/04/2026 | Versão inicial com ADR-001 a ADR-004 | André Vinícius |
