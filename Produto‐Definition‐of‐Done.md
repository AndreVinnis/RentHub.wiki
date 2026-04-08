# Definition of Done

**Última atualização:** 06/04/2026  
**Responsável:** Scrum Master — André Vinícius

---

## O que é o Definition of Done?

O Definition of Done (DoD) é o conjunto de critérios que **toda** história de usuário deve atender antes de ser considerada concluída. Não é uma checklist opcional — é um contrato do time consigo mesmo.

Se uma história não atende ao DoD, ela volta para o backlog. Sem exceções.

---

## Critérios obrigatórios

### 1. Funcionalidade implementada

- O comportamento descrito na user story foi desenvolvido e funciona conforme o esperado.
- Todos os critérios de aceite definidos para a história foram atendidos.

### 2. Teste unitário do caminho feliz

- Existe ao menos um teste unitário cobrindo o **caminho feliz** da funcionalidade — ou seja, o fluxo principal quando tudo ocorre como esperado.
- O teste é automatizado e faz parte do repositório.
- O teste passa com sucesso localmente antes do merge.

> **Caminho feliz** é o fluxo em que o usuário fornece dados válidos e o sistema responde corretamente. Exemplo: usuário informa um CPF válido → sistema aceita e avança o cadastro.

### 3. Código revisado

- O código passou por revisão de ao menos um outro membro do time via Pull Request.
- Comentários do revisor foram respondidos ou resolvidos antes do merge.

### 4. Sem erros conhecidos

- Nenhum bug identificado durante o desenvolvimento ou revisão está em aberto para aquela história.
- Erros encontrados foram corrigidos ou registrados como nova história no backlog.

### 5. Integrado à branch principal

- O código foi integrado à branch `main` (ou `develop`, conforme acordado no time).
- O pipeline de CI passa sem falhas após o merge.

### 6. Documentação mínima atualizada

- Se a história altera um fluxo de usuário relevante, a wiki foi atualizada.

---

## O que o DoD não exige (por enquanto)

Os itens abaixo estão **fora** do DoD **neste momento**. Podem ser incorporados em sprints futuros conforme a necessidade.

| Item | Motivo da exclusão |
|------|--------------------|
| Cobertura mínima de testes (ex: 80%) | Inviável no estágio inicial sem comprometer a velocidade |
| Testes de integração | Complexidade alta para o momento atual |
| Testes de caminho triste | Desejável, mas não obrigatório agora |
| Aprovação de design / UX | Time sem designer dedicado |
| Testes de performance | Fora do escopo do MVP |

---

## Exemplo aplicado

**História:** US-03 — Como usuário, quero informar meu CPF no cadastro, para que o sistema valide minha identidade.

**Caminho feliz:** usuário informa um CPF com formato e dígitos verificadores válidos → sistema aceita e avança o cadastro.

**Teste unitário esperado:**

```python
def test_cpf_valido_deve_ser_aceito():
    resultado = validar_cpf("529.982.247-25")
    assert resultado is True
```

**DoD atendido quando:**
- [x] Validação de CPF implementada no backend
- [x] Teste acima passa com sucesso
- [x] Pull Request aprovado por um membro do time
- [x] Nenhum bug em aberto para esta história
- [x] Código integrado à branch principal sem falha no CI

---

## Histórico de revisões

| Data | Alteração | Autor |
|------|-----------|-------|
| 06/04/2026 | Versão inicial criada | André Vinícius |
