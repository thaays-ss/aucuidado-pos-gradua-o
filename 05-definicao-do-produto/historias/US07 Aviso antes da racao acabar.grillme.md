# Grill-me · US07 Ser avisado antes de a ração acabar

História: [US07 Aviso antes da racao acabar.md](US07%20Aviso%20antes%20da%20racao%20acabar.md) · Testes: [US07 Aviso antes da racao acabar.teste.md](US07%20Aviso%20antes%20da%20racao%20acabar.teste.md)
Data: 04/12/2026

> **Modo de geração:** decisões **tomadas pelo agente com a opção recomendada**, a pedido da PM. **Precisam de validação.**

## Contexto e base

- [PRD v2](../08-aucuidado-prd-v2.md): HU06, RF14, RF24, RN05.
- Protótipo de 28/11: previsão por gramas informados ou peso × fator; estados Em dia, Vencendo (≤ 7 dias) e Atrasada; bloco "Recompra do X" com "Ver ofertas".

## Decisões (propostas pelo agente)

| # | Pergunta | Decisão proposta | Vira |
|---|---|---|---|
| 1 | Com quantos dias avisar? | 7 dias (como no PRD) | RN04 |
| 2 | Como o tutor informa compra feita fora do app? | Botão "Já comprei" com data e pacote | RN06 |
| 3 | Alimentação "Mista"? | Usa metade do consumo calculado | RN02 |
| 4 | Pet sem dados de ração? | Convite para informar a ração | RN01 |
| 5 | Com recompra ativa, dois avisos? | Não; vale o aviso da recompra | RN08 |
| 6 | Ave, peixe, natural? | Sem previsão, salvo se informar gramas por dia | RN09 |

## Pendências

1. Validar todas as decisões acima.
2. **Validação veterinária** dos fatores de consumo e da regra de "Mista = metade".
3. Diferenças em relação ao protótipo: não há "Já comprei"; "Mista" usa o consumo cheio; não há convite quando faltam dados.
