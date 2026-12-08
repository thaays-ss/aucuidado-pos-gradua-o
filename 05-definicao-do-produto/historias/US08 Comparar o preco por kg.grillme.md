# Grill-me · US08 Comparar o preço por kg entre lojas

História: [US08 Comparar o preco por kg.md](US08%20Comparar%20o%20preco%20por%20kg.md) · Testes: [US08 Comparar o preco por kg.teste.md](US08%20Comparar%20o%20preco%20por%20kg.teste.md)
Data: 04/12/2026

> **Modo de geração:** decisões **tomadas pelo agente com a opção recomendada**, a pedido da PM. **Precisam de validação.**

## Contexto e base

- [PRD v2](../08-aucuidado-prd-v2.md): HU05, RF13, RN07, RM09.
- Protótipo de 28/11: 3 lojas, ordenação por preço por kg, entrega e avaliação; ordem padrão pela preferência ("equilíbrio" sem preferência); selos "Sem estoque agora", "Mais bem avaliada", "Economiza R$ X por mês".

## Decisões (propostas pelo agente)

| # | Pergunta | Decisão proposta | Vira |
|---|---|---|---|
| 1 | Economia mensal usa preço por kg? | Sim; o protótipo usa preço do pacote ÷ kg, que dá o mesmo resultado para pacotes iguais | RN04 |
| 2 | Sem estoque pode ser escolhida? | Não; vai para o fim | RN03 |
| 3 | Todas sem estoque? | Sugere rações parecidas | Seção 5 |
| 4 | Comparar tamanhos de pacote diferentes? | Fora desta história; cada produto tem um tamanho | — |
| 5 | Loja fora do ar no MVP? | Oferta some, com aviso | RN08 |

## Pendências

1. Validar todas as decisões acima.
2. Comparar pacotes de tamanhos diferentes do mesmo produto (ex.: 3 kg × 15 kg) pode ser importante para o Seu Valdi. Avaliar uma história nova.
3. Diferença em relação ao protótipo: não há estado "todas sem estoque" com "Ver parecidas".
