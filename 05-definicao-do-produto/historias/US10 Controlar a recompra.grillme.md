# Grill-me · US10 Confirmar, adiar, alterar ou cancelar a recompra

História: [US10 Controlar a recompra.md](US10%20Controlar%20a%20recompra.md) · Testes: [US10 Controlar a recompra.teste.md](US10%20Controlar%20a%20recompra.teste.md)
Data: 04/12/2026

> **Modo de geração:** decisões **tomadas pelo agente com a opção recomendada**, a pedido da PM. **Precisam de validação.**

## Contexto e base

- [PRD v2](../08-aucuidado-prd-v2.md): HU07, RF15, RF16, RN06, CA09, CA10; recompra no Plus (MVP); tudo liberado no teste.
- Protótipo de 28/11: configurar quantidade 1 a 5, duração, frete e total; aviso com confirmar, adiar 3/7/14, alterar e cancelar; "Ativar de novo"; durações fixas de itens que não são ração.

## Decisões (propostas pelo agente)

| # | Pergunta | Decisão proposta | Vira |
|---|---|---|---|
| 1 | Quantas recompras por produto e pet? | Uma | RN09 |
| 2 | Adiar gera novo aviso? | Sim, 3 dias antes da nova data | RN06 |
| 3 | Alterar mostra a nova data antes de salvar? | Sim | RN07 |
| 4 | Ração incompatível depois de editar o perfil? | Troca e avisa no próximo aviso (como no protótipo) | RN12 |
| 5 | Limite de adiamentos? | Sem limite | — |

## Pendências

1. Validar todas as decisões acima.
2. Avaliar se adiar sem limite pode ser usado para "pausar" indefinidamente; talvez limitar a 3 adiamentos seguidos.
3. Diferença em relação ao protótipo: aviso de recompra existente e de ração trocada não existem.
4. Risco do PRD: recompra no Plus pode travar a adesão; medir no teste.
