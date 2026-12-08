# Grill-me · US06 Agendar a vacina atrasada pelo lembrete

História: [US06 Agendar a vacina pelo lembrete.md](US06%20Agendar%20a%20vacina%20pelo%20lembrete.md) · Testes: [US06 Agendar a vacina pelo lembrete.teste.md](US06%20Agendar%20a%20vacina%20pelo%20lembrete.teste.md)
Data: 04/12/2026

> **Modo de geração:** decisões **tomadas pelo agente com a opção recomendada**, a pedido da PM (gerar US05 a US20 de uma vez). **Precisam de validação.**

## Contexto e base

- [PRD v2](../08-aucuidado-prd-v2.md): HU09, RF11, RF17, RN08, RM10, CA12 do PRD 06.
- Protótipo de 28/11: agendamento em 3 etapas, grupos de motivo, horários simulados, preços por local e porte, reagendar e cancelar, link para atendimento público.

## Decisões (propostas pelo agente)

| # | Pergunta | Decisão proposta | Vira |
|---|---|---|---|
| 1 | Motivo vem preenchido pelo lembrete? | Sim, e pode ser trocado | RN01 |
| 2 | Quais locais aparecem? | Só os que oferecem o serviço e atendem a espécie | RN02 |
| 3 | Mais de um agendamento do mesmo serviço? | Não; avisa e oferece ver ou reagendar | RN06 |
| 4 | O que acontece depois da data sem registro? | Fica como "Aconteceu? Registre a [vacina]" | RN08 |
| 5 | Confirmação no MVP? | "Aguardando confirmação" até a clínica confirmar | RN10 |
| 6 | Lembrete da véspera? | Push no MVP (US19) | RN11 |

## Pendências

1. Validar todas as decisões acima.
2. Textos novos propostos: sem horário em 15 dias, já existe agendamento, horário ocupado, clínica recusou, "Aconteceu? Registre a [vacina]".
3. Diferenças em relação ao protótipo: não há bloqueio de agendamento duplicado nem o estado "Aconteceu? Registre".
4. MVP: definir política de cancelamento das clínicas parceiras (prazo, multa).
