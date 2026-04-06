# Visão do produto

**Última atualização:** 06/04/2026  
**Responsável:** Product Owner — André Vinícius Barros Macambira

---

## Declaração de visão

> Para **locadores e locatários** que precisam de uma plataforma confiável,  
> o **RentHub** é um sistema de aluguel que conecta pessoas com segurança —  
> oferecendo contratos digitais, pagamentos protegidos e avaliações verificadas  
> para imóveis, veículos e equipamentos.  
>
> Diferente de anúncios avulsos, nossa plataforma cria um ambiente de **confiança mútua**  
> do primeiro contato até a devolução.

---

## Problema central

**Falta de confiança entre locador e locatário.**

| Perspectiva | Dor |
|-------------|-----|
| Locador | Não sabe se o item será devolvido em bom estado |
| Locatário | Não sabe se o anúncio é legítimo ou se será lesado |
| Ambos | Não há histórico verificável nem garantia contratual |

---

## Categorias de aluguel suportadas

- Imóveis (casas, apartamentos, quartos)
- Veículos (carros, motos)
- Equipamentos e ferramentas

---

## Personas

| Persona | Papel | Necessidade principal |
|---------|-------|-----------------------|
| Locador | Cadastra e disponibiliza itens | Garantia de devolução e pagamento seguro |
| Locatário | Busca e reserva itens | Confiança no anúncio e clareza contratual |
| Administrador | Modera a plataforma | Ferramentas de supervisão e resolução de disputas |

> Veja os perfis detalhados em [Personas](https://github.com/AndreVinnis/RentHub/wiki/Produto%E2%80%90Personas).

---

## Pilares de confiança

Todas as funcionalidades do RentHub existem para sustentar ao menos um destes pilares:

1. **Verificação de identidade (KYC simplificado para validação de CPF)** — usuários confirmados antes de transacionar
2. **Contrato digital com assinatura** — acordos formalizados e auditáveis
3. **Pagamento em custódia (simulação sem envolver dinheiro real)** — valor retido até confirmação da devolução
4. **Avaliações verificadas** — reputação construída após cada locação concluída
5. **Histórico de transações** — rastro completo e consultável por ambas as partes

> Qualquer nova funcionalidade proposta deve ser avaliada contra estes pilares antes de entrar no backlog.

---

## Métricas de sucesso (OKRs do MVP)

| Métrica | Meta | Como medir |
|---------|------|------------|
| Taxa de locações sem disputa | > 80% | Proporção de contratos encerrados sem abertura de chamado |
| NPS da plataforma | > 40 | Pesquisa ao final de cada locação |
| Tempo médio de reserva | < 5 min | Do cadastro do item até assinatura do contrato |
| Itens cadastrados no MVP | 50+ | Contagem no painel administrativo |

---

## O que está fora do escopo (por enquanto)

- Seguro para itens de alto valor
- App mobile nativo
- Integração com sistemas de crédito
- Aluguel de itens digitais ou serviços

---

## Histórico de revisões

| Data | Alteração | Autor |
|------|-----------|-------|
| 06/04/2026 | Versão inicial criada | André Vinícius |
