# Cerimônias Scrum

**Última atualização:** 08/04/2026  
**Responsável:** Scrum Master — André Vinícius

---

## Visão geral

O RentHub adota o Scrum com sprints de **2 semanas**. As cerimônias são o espaço oficial do time para planejar, sincronizar e melhorar continuamente. Elas não são opcionais — são o que transforma trabalho individual em trabalho de time.

O formato é **híbrido**: cerimônias que exigem decisão e alinhamento acontecem de forma síncrona (chamada). As de acompanhamento diário acontecem de forma assíncrona (chat).

---

## Calendário do sprint

```
Semana 1
  Segunda   — Sprint Planning (síncrona)
  Ter–Sex   — Daily assíncrona

Semana 2
  Seg–Qui   — Daily assíncrona
  Sexta     — Sprint Review + Retrospectiva (síncrona)
  Sexta     — Backlog Refinement (logo após a retro, mesmo dia)
```

> O Backlog Refinement acontece no final do sprint para que o próximo Sprint Planning já comece com as histórias preparadas.

---

## Sprint Planning

**Formato:** síncrona — chamada  
**Quando:** segunda-feira do início de cada sprint  
**Duração:** até 1 hora  
**Participantes:** todo o time

### Objetivo

Decidir o que será desenvolvido no sprint e como. Ao final, o time deve ter um **Sprint Goal** claro e um conjunto de histórias comprometidas no Sprint Backlog.

### Como conduzir

1. O Scrum Master abre a reunião revisando o Sprint Goal do sprint anterior — foi atingido?
2. O Product Owner apresenta as histórias prioritárias do backlog, explicando o valor de cada uma.
3. O time discute e estima o esforço de cada história (ver seção de estimativas abaixo).
4. O time seleciona as histórias que cabem no sprint com base na capacidade disponível.
5. O Scrum Master registra o Sprint Goal e o Sprint Backlog no board.

### Sprint Goal

Cada sprint deve ter um objetivo em uma frase — o resultado de negócio que o time busca, não uma lista de tarefas.

**Exemplo:** "Ao final deste sprint, um usuário consegue se cadastrar, validar seu CPF e fazer login na plataforma."

---

## Daily Scrum

**Formato:** assíncrona — mensagem no canal do time  
**Quando:** todos os dias úteis do sprint, exceto segunda do Planning e sexta da Review  
**Prazo:** até as 10h da manhã  
**Participantes:** todo o time

### Objetivo

Manter o time sincronizado e identificar impedimentos rapidamente, sem precisar de chamada diária.

### Formato da mensagem

Cada membro publica uma mensagem curta com três pontos:

```
✅ Fiz ontem: [o que foi feito]
🔨 Farei hoje: [o que está planejado]
⚠️ Impedimento: [bloqueio ou nenhum]
```

**Exemplo:**
```
✅ Fiz ontem: implementei a validação de CPF e escrevi o teste unitário
🔨 Farei hoje: abrir o PR e iniciar a tela de confirmação de e-mail
⚠️ Impedimento: nenhum
```

### Regras

- Seja objetivo — não é relatório, é sincronização.
- Se houver impedimento real, o Scrum Master agenda uma chamada rápida para resolver.
- Ausência sem aviso deve ser comunicada no canal antes das 10h.

---

## Sprint Review

**Formato:** síncrona — chamada  
**Quando:** sexta-feira do último dia do sprint  
**Duração:** até 45 minutos  
**Participantes:** todo o time

### Objetivo

Apresentar o que foi construído no sprint e validar se as histórias atendem ao Definition of Done. É o momento de inspecionar o incremento — não de fazer demonstração para impressionar.

### Como conduzir

1. O time apresenta cada história concluída, demonstrando a funcionalidade funcionando.
2. Para cada história, verifica-se o DoD: teste unitário passou? PR aprovado? Código integrado?
3. Histórias que não atendem ao DoD voltam para o backlog — não são contabilizadas como entregues.
4. O Product Owner atualiza o status do backlog.
5. O time registra o que foi entregue no [Histórico de Sprints](Processo-Sprints).

---

## Retrospectiva

**Formato:** síncrona — chamada (logo após a Review)  
**Quando:** sexta-feira do último dia do sprint, imediatamente após a Review  
**Duração:** até 30 minutos  
**Participantes:** todo o time

### Objetivo

Inspecionar o processo — não o produto. O que funcionou? O que atrapalhou? O que o time vai mudar no próximo sprint?

### Formato padrão — Start / Stop / Continue

Cada membro responde às três perguntas:

| Pergunta | Significado |
|----------|-------------|
| **Start** | O que devemos começar a fazer? |
| **Stop** | O que devemos parar de fazer? |
| **Continue** | O que está funcionando e devemos manter? |

Ao final, o time escolhe **no máximo 2 ações concretas** para implementar no próximo sprint. Sem ação definida, a retro não serve para nada.

> As ações decididas na retro são registradas no [Histórico de Sprints](Processo-Sprints) junto com o sprint correspondente.

---

## Backlog Refinement

**Formato:** síncrona — chamada (logo após a Retrospectiva)  
**Quando:** sexta-feira do último dia do sprint  
**Duração:** até 30 minutos  
**Participantes:** todo o time

### Objetivo

Preparar as histórias candidatas ao próximo sprint: clarificar critérios de aceite, quebrar histórias grandes e estimar esforço. Quando o Sprint Planning começar na segunda, o trabalho de refinamento já estará feito.

### Como conduzir

1. O Product Owner apresenta as histórias candidatas ao próximo sprint.
2. O time discute critérios de aceite — o que precisa ser verdade para a história estar pronta?
3. Histórias muito grandes são quebradas em histórias menores.
4. O time estima cada história usando a escala de story points (ver abaixo).

---

## Estimativas — Story Points

O time usa a sequência de Fibonacci simplificada para estimar esforço:

| Points | Significado |
|--------|-------------|
| 1 | Trivial — menos de 2 horas |
| 2 | Simples — meio dia |
| 3 | Médio — 1 dia |
| 5 | Complexo — 2 a 3 dias |
| 8 | Muito complexo — considerar quebrar a história |

> História estimada em 8 ou mais deve ser quebrada antes de entrar no sprint.

### Planning Poker

Para estimar, o time usa Planning Poker:

1. O Product Owner lê a história em voz alta.
2. Cada membro escolhe um número em silêncio.
3. Todos revelam ao mesmo tempo.
4. Se houver divergência grande, os extremos explicam seu raciocínio.
5. O time vota novamente até convergir.

---

## Papéis no Scrum

| Papel | Responsável | Responsabilidades principais |
|-------|-------------|------------------------------|
| Scrum Master | André Vinícius | Facilitar cerimônias, remover impedimentos, proteger o time |
| Product Owner | André Vinícius | Priorizar o backlog, representar o produto, validar entregas |
| Dev Team | André Luan | Desenvolver, testar e entregar as histórias do sprint |

---

## Histórico de revisões

| Data | Alteração | Autor |
|------|-----------|-------|
| 06/04/2026 | Versão inicial criada | André Vinícius |
