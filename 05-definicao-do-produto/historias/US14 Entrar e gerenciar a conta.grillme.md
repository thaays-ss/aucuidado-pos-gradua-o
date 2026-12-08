# Grill-me · US14 Entrar e gerenciar a conta (MVP)

História: [US14 Entrar e gerenciar a conta.md](US14%20Entrar%20e%20gerenciar%20a%20conta.md) · Testes: [US14 Entrar e gerenciar a conta.teste.md](US14%20Entrar%20e%20gerenciar%20a%20conta.teste.md)
Data: 04/12/2026

> **Modo de geração:** decisões **tomadas pelo agente com a opção recomendada**, a pedido da PM. **Precisam de validação.**

## Contexto e base

- [PRD v2](../08-aucuidado-prd-v2.md): RM01; login, conta e LGPD completa no MVP (decisão da PM).
- Protótipo de 28/11: login simulado; dados com e-mail, celular de 10 ou 11 dígitos, senha de 6 caracteres, CEP de 8 dígitos e UF.

## Decisões (propostas pelo agente)

| # | Pergunta | Decisão proposta | Vira |
|---|---|---|---|
| 1 | Quando pedir a conta? | Depois do Perfil pronto do primeiro pet | RN01 |
| 2 | Força da senha? | 8 caracteres com letra e número (o protótipo usa 6) | RN03 |
| 3 | Dupla validação como? | Código por e-mail em celular novo | RN04 |
| 4 | Bloqueio por tentativas? | 5 erros, 15 minutos, e-mail de alerta | RN05 |
| 5 | Login social (Google, Apple)? | Fora do MVP | — |
| 6 | Validade da sessão? | 30 dias sem uso | RN10 |
| 7 | Endereço obrigatório? | Só na compra | RN08 |

## Pendências

1. Validar as decisões acima.
2. Avaliar login com Google e Apple: reduz atrito para o Seu Valdi, mas exige mais integração.
3. Código por SMS como alternativa ao e-mail (custo).
4. Definir o que acontece com o rascunho do pet se o tutor não criar a conta (fica só no celular).
