# Grill-me · US12 Achar atendimento público

História: [US12 Achar atendimento publico.md](US12%20Achar%20atendimento%20publico.md) · Testes: [US12 Achar atendimento publico.teste.md](US12%20Achar%20atendimento%20publico.teste.md)
Data: 04/12/2026

> **Modo de geração:** decisões **tomadas pelo agente com a opção recomendada**, a pedido da PM. **Precisam de validação.**

## Contexto e base

- [PRD v2](../08-aucuidado-prd-v2.md): HU11, RF20, RM14, CA17; só atendimento público entra no MVP.
- Protótipo de 28/11: 5 serviços com sugestão personalizada; link no agendamento; SinPatinhas citado na ajuda do microchip.

## Decisões (propostas pelo agente)

| # | Pergunta | Decisão proposta | Vira |
|---|---|---|---|
| 1 | O que vira destaque? | Castração, vacinação ou microchip, conforme o perfil | RN01 |
| 2 | Validade da informação? | Some se não for atualizada há mais de 6 meses | RN02 |
| 3 | Como definir a região? | Localização, senão CEP, senão pede o CEP | RN04 |
| 4 | O app agenda serviço público? | Não; leva ao canal oficial | RN06 |
| 5 | Tutor pode corrigir informação? | "Informar problema" | RN05 |

## Pendências

1. Validar as decisões acima.
2. Definir as cidades do lançamento do MVP e quem faz a curadoria (custo operacional).
3. Diferenças em relação ao protótipo: não há fonte, data de atualização, filtros por tipo nem "Informar problema".
