# Grill-me · US15 Consentimento e privacidade (MVP)

História: [US15 Consentimento e privacidade.md](US15%20Consentimento%20e%20privacidade.md) · Testes: [US15 Consentimento e privacidade.teste.md](US15%20Consentimento%20e%20privacidade.teste.md)
Data: 04/12/2026

> **Modo de geração:** decisões **tomadas pelo agente com a opção recomendada**, a pedido da PM. **Precisam de validação**, inclusive jurídica.

## Contexto e base

- [PRD v2](../08-aucuidado-prd-v2.md): RM02, RM03, RM05; LGPD completa no MVP (decisão da PM).
- One-pager: criptografia, termos visíveis, opt-in e opt-out, anonimização, revogação.

## Decisões (propostas pelo agente)

| # | Pergunta | Decisão proposta | Vira |
|---|---|---|---|
| 1 | Quais consentimentos? | Dados do pet, localização, parceiro, comunicações, análises | Seção 3 |
| 2 | Quais são obrigatórios? | Só dados do pet | RN03 |
| 3 | Quando pedir? | No momento de uso, não tudo no início | RN04 |
| 4 | Consentimento de parceiro é geral ou por parceiro? | Por parceiro | Seção 3 |
| 5 | Revogar dados do pet? | Leva à exclusão da conta | RN07 |
| 6 | Política nova sem aceite? | Só exportar ou excluir | RN08 |

## Pendências

1. Validar as decisões acima.
2. **Revisão jurídica** da política, dos termos e das bases legais (consentimento × execução de contrato para compras).
3. Definir o encarregado de dados (DPO) e o canal de contato.
4. Definir se dados de saúde de animais são "sensíveis" para a LGPD; a proposta é tratá-los como tal por cautela.
