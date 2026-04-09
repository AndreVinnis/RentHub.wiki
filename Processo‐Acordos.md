# Acordos do time

**Última atualização:** 09/04/2026  
**Responsável:** Scrum Master — André Vinícius

---

## O que são os acordos do time?

São as convenções que o time definiu para trabalhar de forma consistente e profissional. Seguir esses acordos reduz fricção, evita retrabalho e mantém o repositório e a comunicação organizados.

Qualquer alteração nos acordos deve ser proposta na Retrospectiva e aprovada por todo o time antes de entrar nesta página.

---

## Comunicação

**Ferramenta principal:** Microsoft Teams

### Estrutura de canais

| Canal | Finalidade |
|-------|------------|
| `#geral` | Avisos importantes e comunicados do time |
| `#daily` | Publicação das dailies assíncronas |
| `#dev` | Discussões técnicas, dúvidas de código e decisões de implementação |
| `#produto` | Discussões sobre backlog, histórias e priorização |
| `#links` | Links úteis, referências e materiais de estudo |

### Regras de comunicação

- Dúvidas técnicas vão no `#dev` — não no privado. Isso distribui o conhecimento para todo o time.
- Decisões importantes tomadas em chamada devem ser resumidas por escrito no canal correspondente logo após a reunião.
- Mensagens privadas são para assuntos pessoais. Tudo relacionado ao projeto vai nos canais.
- Tempo máximo de resposta esperado: **4 horas** em dias úteis.
- Reuniões síncronas são feitas pelo Microsoft Teams — as gravações devem ser salvas na aba "Arquivos" do canal `#geral`.

---

## Convenções de Git

**Plataforma:** GitHub  
**Branch principal:** `main`  
**Branch de desenvolvimento:** `develop`

### Fluxo de trabalho

```
main ← develop ← feature/RH-XX-descricao-curta
```

- Todo desenvolvimento acontece em branches de feature criadas a partir de `develop`.
- Nenhum commit é feito diretamente em `main` ou `develop`.
- `develop` é integrada em `main` apenas ao final do sprint, após a Sprint Review.

### Nomenclatura de branches

O padrão é: `feature/RH-XX-descricao-curta`

| Tipo | Prefixo | Exemplo |
|------|---------|---------|
| Nova funcionalidade | `feature/` | `feature/RH-03-validacao-cpf` |
| Correção de bug | `fix/` | `fix/RH-12-erro-login` |
| Ajuste de documentação | `docs/` | `docs/RH-00-atualiza-wiki` |
| Melhoria técnica | `chore/` | `chore/RH-00-configura-ci` |

> O número após o prefixo é o ID da issue no Jira. Isso garante rastreabilidade entre o código e o backlog.

### Commits

O time usa o padrão **Conventional Commits**:

```
tipo(escopo): descrição curta em minúsculas
```

| Tipo | Quando usar |
|------|-------------|
| `feat` | Nova funcionalidade |
| `fix` | Correção de bug |
| `test` | Adição ou correção de testes |
| `docs` | Alteração em documentação |
| `chore` | Configuração, dependências, CI |
| `refactor` | Melhoria de código sem mudar comportamento |

**Exemplos:**

```
feat(auth): adiciona validação de CPF no cadastro
fix(contrato): corrige geração de PDF para nomes com acento
test(auth): adiciona teste do caminho feliz para login
docs(wiki): atualiza página de acordos do time
```

### Pull Requests

- Todo PR deve referenciar o ID da issue no título: `[RH-03] Validação de CPF no cadastro`
- O PR deve ter uma descrição com: o que foi feito, como testar e prints se houver interface.
- PRs sem descrição não serão revisados.
- O autor do PR não faz o próprio merge — exceto os membros com permissão de bypass definida nas Branch Protection Rules.
- PRs devem ser revisados em até **24 horas** após a abertura.

---

## Convenções de código

- Idioma do código: **inglês** — variáveis, funções, classes e comentários técnicos.
- Idioma da documentação e commits: **português**.
- Toda função não trivial deve ter um comentário explicando o **porquê**, não o **o quê**.
- Não commitar código comentado — se não está sendo usado, é removido.
- Não commitar arquivos de ambiente (`.env`) — usar `.env.example` com as variáveis sem valores.

---

## Convenções de testes

- Testes ficam em diretório separado espelhando a estrutura do código principal.
- Nome do arquivo de teste: `NomeDoModuloTest.java` (ou equivalente na linguagem escolhida).
    - Ex: `UserServiceTest.java`
- Nome do teste deve descrever o comportamento esperado: `testNomeDaFunção_WhenCondiçãoPassada_ShouldOqueDeveFazerOuRetornar`.
    - Ex: `testFindById_WhenPassExistedId_ShouldReturnUser`
- Todo PR que implementa uma história deve incluir ao menos o teste do caminho feliz — conforme o Definition of Done.

---

## Disponibilidade do time

| Membro | Horário disponível | Fuso |
|--------|-------------------|------|
| _[nome]_ | _[horário]_ | _[fuso]_ |
| _[nome]_ | _[horário]_ | _[fuso]_ |

> Compromissos fora do horário acordado devem ser comunicados com pelo menos **24 horas** de antecedência no canal `#geral`.

---

## Histórico de revisões

| Data | Alteração | Autor |
|------|-----------|-------|
| 09/04/2026 | Versão inicial criada | André Vinícius |
