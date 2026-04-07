# User stories

**Última atualização:** 06/04/2026  
**Responsável:** Product Owner — André Vinícius

---

## Como ler esta página

Cada história segue o formato:

> **Como** [persona], **quero** [ação], **para** [valor].

As histórias estão agrupadas por **épico** e priorizadas com o método MoSCoW:

| Prioridade | Significado |
|------------|-------------|
| 🔴 Must have | Essencial — sem isso o produto não funciona |
| 🟡 Should have | Importante — agrega valor significativo |
| 🟢 Could have | Desejável — melhora a experiência, mas não é bloqueante |
| ⚪ Won't have | Fora do escopo atual |

---

## Épico 1 — Autenticação e verificação

Pilar relacionado: **Verificação de identidade**

| ID | História | Prioridade |
|----|----------|------------|
| US-01 | Como **visitante**, quero me cadastrar com e-mail e senha, para acessar a plataforma. | 🔴 Must |
| US-02 | Como **visitante**, quero confirmar meu e-mail após o cadastro, para ativar minha conta com segurança. | 🔴 Must |
| US-03 | Como **usuário**, quero informar meu CPF no cadastro, para que o sistema valide minha identidade. | 🔴 Must |
| US-04 | Como **usuário**, quero fazer login com e-mail e senha, para acessar minha conta. | 🔴 Must |
| US-05 | Como **usuário**, quero recuperar minha senha por e-mail, para não perder acesso à conta. | 🟡 Should |

### Critérios de aceite — US-03 (exemplo detalhado)

**Dado** que o usuário está preenchendo o cadastro,  
**quando** ele informa o CPF,  
**então** o sistema deve validar o formato (11 dígitos, sem letras) e verificar se é um CPF matematicamente válido.

**Dado** que o CPF informado é inválido,  
**quando** o usuário tenta avançar,  
**então** o sistema exibe a mensagem "CPF inválido. Verifique os dados e tente novamente."

**Dado** que o CPF já está cadastrado na plataforma,  
**quando** o usuário tenta se cadastrar,  
**então** o sistema exibe a mensagem "Este CPF já possui uma conta. Faça login ou recupere sua senha."

---

## Épico 2 — Gestão de itens

Pilar relacionado: **Histórico de transações**

| ID | História | Prioridade |
|----|----------|------------|
| US-06 | Como **locador**, quero cadastrar um item com título, descrição, categoria, fotos e valor diário, para disponibilizá-lo para aluguel. | 🔴 Must |
| US-07 | Como **locador**, quero definir a disponibilidade do meu item por datas, para evitar conflitos de reserva. | 🔴 Must |
| US-08 | Como **locador**, quero editar as informações do meu item a qualquer momento, para mantê-las atualizadas. | 🟡 Should |
| US-09 | Como **locador**, quero pausar ou remover um item da listagem, para retirá-lo temporariamente sem perder o cadastro. | 🟡 Should |
| US-10 | Como **locador**, quero ver todas as solicitações de locação dos meus itens em um painel, para gerenciá-las com facilidade. | 🔴 Must |

---

## Épico 3 — Busca e reserva

Pilar relacionado: **Avaliações verificadas**

| ID | História | Prioridade |
|----|----------|------------|
| US-11 | Como **locatário**, quero buscar itens por categoria (imóvel, veículo, equipamento), para encontrar o que preciso. | 🔴 Must |
| US-12 | Como **locatário**, quero filtrar itens por período de disponibilidade, para ver apenas os disponíveis na minha data. | 🔴 Must |
| US-13 | Como **locatário**, quero ver as avaliações e o histórico do locador na página do item, para decidir com mais segurança. | 🟡 Should |
| US-14 | Como **locatário**, quero solicitar a locação de um item escolhendo as datas, para iniciar o processo de reserva. | 🔴 Must |
| US-15 | Como **locador**, quero aprovar ou recusar uma solicitação de locação, para ter controle sobre quem aluga meu item. | 🔴 Must |

---

## Épico 4 — Contratos

Pilar relacionado: **Contrato digital com assinatura**

| ID | História | Prioridade |
|----|----------|------------|
| US-16 | Como **plataforma**, quero gerar automaticamente um contrato com os dados da locação (partes, item, período e valor), para formalizar o acordo. | 🔴 Must |
| US-17 | Como **locatário**, quero visualizar o contrato antes de assinar, para entender os termos do aluguel. | 🔴 Must |
| US-18 | Como **locatário**, quero aceitar o contrato digitalmente com registro de data e hora, para formalizar minha parte no acordo. | 🔴 Must |
| US-19 | Como **locador**, quero assinar o contrato digitalmente após a aprovação do locatário, para confirmar o aluguel. | 🔴 Must |
| US-20 | Como **usuário**, quero acessar o PDF do contrato assinado a qualquer momento, para consultá-lo quando necessário. | 🟡 Should |

---

## Épico 5 — Pagamentos (simulado)

Pilar relacionado: **Pagamento em custódia**

| ID | História | Prioridade |
|----|----------|------------|
| US-21 | Como **locatário**, quero realizar o pagamento simulado após assinar o contrato, para confirmar a reserva. | 🔴 Must |
| US-22 | Como **plataforma**, quero manter o pagamento com status "em custódia" até a confirmação da devolução, para proteger ambas as partes. | 🔴 Must |
| US-23 | Como **locatário**, quero confirmar a devolução do item na plataforma, para liberar o pagamento ao locador. | 🔴 Must |
| US-24 | Como **locador**, quero confirmar o recebimento do item devolvido, para encerrar a locação e receber o valor. | 🔴 Must |
| US-25 | Como **usuário**, quero ver o status do pagamento em tempo real (em custódia, liberado, cancelado), para acompanhar a transação. | 🟡 Should |

---

## Épico 6 — Avaliações

Pilar relacionado: **Avaliações verificadas**

| ID | História | Prioridade |
|----|----------|------------|
| US-26 | Como **locatário**, quero avaliar o locador e o item após a devolução confirmada, para contribuir com a reputação da plataforma. | 🔴 Must |
| US-27 | Como **locador**, quero avaliar o locatário após o encerramento da locação, para registrar minha experiência. | 🔴 Must |
| US-28 | Como **usuário**, quero ver a média de avaliações e os comentários de outros usuários no perfil de cada pessoa, para tomar decisões mais seguras. | 🟡 Should |
| US-29 | Como **plataforma**, quero bloquear avaliações para locações que ainda não foram encerradas, para garantir que apenas experiências reais sejam avaliadas. | 🔴 Must |

---

## Épico 7 — Painel administrativo

Pilar relacionado: **Histórico de transações**

| ID | História | Prioridade |
|----|----------|------------|
| US-30 | Como **administrador**, quero visualizar todas as locações com seus status, para ter visibilidade geral da plataforma. | 🔴 Must |
| US-31 | Como **administrador**, quero gerenciar usuários (visualizar, suspender, reativar), para manter a integridade da plataforma. | 🔴 Must |
| US-32 | Como **administrador**, quero moderar anúncios de itens (aprovar, reprovar, remover), para garantir a qualidade do conteúdo. | 🟡 Should |
| US-33 | Como **administrador**, quero acessar o histórico completo de qualquer locação, para intervir em disputas com informação suficiente. | 🔴 Must |

---

## Resumo do backlog

| Épico | Total de histórias | Must | Should | Could |
|-------|--------------------|------|--------|-------|
| Autenticação e verificação | 5 | 4 | 1 | 0 |
| Gestão de itens | 5 | 3 | 2 | 0 |
| Busca e reserva | 5 | 4 | 1 | 0 |
| Contratos | 5 | 4 | 1 | 0 |
| Pagamentos | 5 | 4 | 1 | 0 |
| Avaliações | 4 | 3 | 1 | 0 |
| Painel administrativo | 4 | 3 | 1 | 0 |
| **Total** | **33** | **25** | **8** | **0** |

---

## Histórico de revisões

| Data | Alteração | Autor |
|------|-----------|-------|
| 06/04/2026 | Versão inicial criada com 33 histórias em 7 épicos | André Vinícius |
