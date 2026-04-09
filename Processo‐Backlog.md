# Gestão do backlog

**Última atualização:** 09/04/2026  
**Responsável:** Product Owner — André Vinícius

---

## O que é o backlog?

O backlog é a lista ordenada de tudo que precisa ser feito no produto. Ele é vivo — cresce, encolhe e muda de ordem conforme o time aprende mais sobre o projeto.

Existem dois backlogs no Scrum:

| Backlog | Dono | Conteúdo |
|---------|------|----------|
| **Product Backlog** | Product Owner | Todas as histórias do produto, ordenadas por prioridade |
| **Sprint Backlog** | Dev Team | Histórias comprometidas para o sprint atual |

O Product Owner é o único responsável por ordenar o Product Backlog. O Dev Team é o único responsável por decidir quanto cabe no Sprint Backlog.

---

## Estados de uma história

Cada história percorre os seguintes estados no board:

```
Backlog → A refinar → Pronta para o sprint → Em progresso → Em revisão → Concluída
```

| Estado | Significado |
|--------|-------------|
| **Backlog** | História identificada, ainda sem refinamento |
| **A refinar** | Candidata ao próximo sprint, precisa de critérios de aceite e estimativa |
| **Pronta para o sprint** | Refinada, estimada e pronta para entrar no Planning |
| **Em progresso** | Sendo desenvolvida no sprint atual |
| **Em revisão** | PR aberto, aguardando revisão do time |
| **Concluída** | Atende ao Definition of Done e foi integrada |

> Uma história só entra no Sprint Planning se estiver no estado **Pronta para o sprint**. Histórias sem refinamento não entram no sprint.

---

## Priorização com MoSCoW

O Product Owner prioriza o backlog usando o método MoSCoW. A cada Backlog Refinement, as histórias são revisadas e reclassificadas se necessário.

| Prioridade | Critério de classificação |
|------------|--------------------------|
| 🔴 Must have | Sem essa história, o produto não funciona ou o pilar de confiança não é atendido |
| 🟡 Should have | Agrega valor real ao usuário, mas existe um contorno temporário sem ela |
| 🟢 Could have | Melhora a experiência, mas pode ficar para depois sem impacto no MVP |
| ⚪ Won't have | Fora do escopo atual — pode ser reavaliada no futuro |

### Perguntas para classificar uma história

Antes de definir a prioridade, o Product Owner responde:

1. Se essa história não for entregue, o produto ainda resolve o problema central?
2. Qual persona é bloqueada se essa história não existir?
3. Essa história sustenta algum pilar de confiança do RentHub?

Se a resposta à pergunta 1 for "não", é Must. Se a resposta à pergunta 3 for "sim", dificilmente é Could ou Won't.

---

## Capacidade do sprint

A capacidade é a quantidade de story points que o time consegue entregar em um sprint. Ela é calculada com base no histórico — mas no início do projeto, o time usa uma estimativa conservadora.

### Capacidade inicial estimada

Com 2 desenvolvedores em sprints de 2 semanas:

| Fator | Valor |
|-------|-------|
| Dias úteis por sprint | 10 dias |
| Horas disponíveis por dev por dia | 4 horas (projeto acadêmico) |
| Total de horas por sprint | 40 horas |
| Velocidade inicial estimada | 20 story points |

> 20 points é um ponto de partida conservador. Após os dois primeiros sprints, o time recalcula a velocidade real com base no que foi efetivamente entregue e usa esse número como referência.

### Velocidade real

A velocidade real é calculada ao final de cada sprint:

```
Velocidade = soma dos story points das histórias que passaram no DoD
```

Histórias parcialmente concluídas não contam — o Scrum não reconhece meio ponto.

---

## Regras do backlog

- Toda nova ideia de funcionalidade entra no backlog como história — nunca diretamente no sprint.
- Nenhuma história entra no sprint sem estar no estado "Pronta para o sprint".
- O Sprint Backlog não pode ser alterado durante o sprint sem acordo de todo o time.
- Bugs encontrados em produção entram no backlog e são priorizados como Must na próxima sprint, salvo se forem críticos — nesse caso, o Scrum Master pode abrir espaço no sprint atual.
- Histórias que não passaram no DoD ao final do sprint voltam para o backlog com o estado "A refinar" — não são reaproveitadas automaticamente no próximo sprint.

---

## Board de tarefas

O time usa o **Jira** como board principal. A estrutura de colunas segue os estados definidos acima e deve ser configurada no projeto Jira antes do início do Sprint 0.

### Configuração do projeto no Jira

- Tipo de projeto: **Scrum**
- Colunas do board: `Backlog`, `A refinar`, `Pronta para o sprint`, `Em progresso`, `Em revisão`, `Concluída`
- Estimativa: **Story Points**
- O Product Owner é o administrador do projeto Jira

### Convenções do board

- Cada issue representa uma história ou uma subtarefa técnica.
- O ID gerado pelo Jira (ex: RH-03) substitui o ID manual das histórias — atualize as referências na wiki conforme o projeto for criado.
- Subtarefas técnicas são criadas como **subtasks** vinculadas à issue pai — não como issues independentes.
- O responsável pela issue é atribuído no momento em que ela entra em "Em progresso".
- O Sprint Goal é registrado no campo "Goal" do sprint no Jira a cada Sprint Planning.

---

## Histórico de revisões

| Data | Alteração | Autor |
|------|-----------|-------|
| 09/04/2026 | Versão inicial criada | André Vinícius |
