# Grill-me · US11 Recompra pausa sem resposta

História: [US11 Recompra pausa sem resposta.md](US11%20Recompra%20pausa%20sem%20resposta.md) · Testes: [US11 Recompra pausa sem resposta.teste.md](US11%20Recompra%20pausa%20sem%20resposta.teste.md)
Data: 04/12/2026

> **Modo de geração:** decisões **tomadas pelo agente com a opção recomendada**, a pedido da PM. **Precisam de validação.** A regra principal (pausar depois de 2 pedidos sem resposta) já foi **confirmada pela PM** no grill do PRD v2.

## Contexto e base

- [PRD v2](../08-aucuidado-prd-v2.md): HU12, RN06, RM15, AJ04, CA15.
- Protótipo de 28/11: pedidos com data vencida são feitos ao abrir o app, até 3 por recompra; não existe estado "Pausada".

## Decisões (propostas pelo agente)

| # | Pergunta | Decisão proposta | Vira |
|---|---|---|---|
| 1 | O que conta como interação? | Qualquer ação no aviso ou na tela da recompra; ver o banner não conta | RN01 |
| 2 | O contador zera quando? | Em qualquer interação | RN02 |
| 3 | Continuar recalcula a data? | Sim, a partir de hoje | RN05 |
| 4 | Pausada volta a ter lembrete de ração? | Sim | RN04 |
| 5 | Contador por recompra ou por tutor? | Por recompra | RN08 |

## Pendências

1. Validar as decisões 1 a 5.
2. MVP: decidir se a pausa também acontece depois de 2 **falhas de pagamento** seguidas (ligado à US18).
3. Ajuste no protótipo (AJ04): trocar "até 3 pedidos automáticos" por "pausa depois de 2".
