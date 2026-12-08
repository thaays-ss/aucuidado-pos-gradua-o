# Grill-me · US09 Saber por que um produto foi recomendado

História: [US09 Motivo da recomendacao.md](US09%20Motivo%20da%20recomendacao.md) · Testes: [US09 Motivo da recomendacao.teste.md](US09%20Motivo%20da%20recomendacao.teste.md)
Data: 04/12/2026

> **Modo de geração:** decisões **tomadas pelo agente com a opção recomendada**, a pedido da PM. **Precisam de validação.**

## Contexto e base

- [PRD v2](../08-aucuidado-prd-v2.md): HU08, RF04, RF12, RF18, RN07, RN09.
- Protótipo de 28/11: motor de regras fixas com "porque" concatenado; "Por que para X:" nos produtos; filtros por alergia e condições; rodapé "Conteúdo ilustrativo…".

## Decisões (propostas pelo agente)

| # | Pergunta | Decisão proposta | Vira |
|---|---|---|---|
| 1 | O tutor pode recusar uma recomendação? | Sim: "Não serve para [nome]", por pet, reversível | RN07 |
| 2 | Tamanho do motivo? | Uma frase, citando o dado usado | RN02 |
| 3 | Rodapé em produtos também? | Só nas orientações de cuidado | RN06 |
| 4 | Perfil incompleto? | Recomenda com o que tem e convida a completar | Seção 5 |

## Pendências

1. Validar todas as decisões acima.
2. "Não serve para [nome]" e "Produtos dispensados" não existem no protótipo (novo ajuste).
3. MVP: definir se o motivo continua por regras fixas ou passa a usar modelo de recomendação (inteligência de dados está no roadmap).
4. Validação veterinária do conteúdo das orientações.
