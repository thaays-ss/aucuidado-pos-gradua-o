# Grill-me · US05 Desfazer uma exclusão

História: [US05 Desfazer uma exclusao.md](US05%20Desfazer%20uma%20exclusao.md) · Testes: [US05 Desfazer uma exclusao.teste.md](US05%20Desfazer%20uma%20exclusao.teste.md)
Data: 04/12/2026

> **Modo de geração:** a PM pediu para gerar as histórias US05 a US20 de uma vez, sem formulário. As decisões abaixo foram **tomadas pelo agente com a opção recomendada** e **precisam de validação** da PM.

## Contexto e base

- [PRD v2](../08-aucuidado-prd-v2.md): HU10, RF09, CA07 do PRD 06, meta "0 erros sem recuperação".
- Protótipo de 28/11: "Excluir" no detalhe do registro, com toast e "Desfazer" por 5 s; sem confirmação.

## Decisões (propostas pelo agente)

| # | Pergunta | Decisão proposta | Vira |
|---|---|---|---|
| 1 | Pedir confirmação antes de excluir? | Não; a proteção é o "Desfazer" (como no protótipo) | RN01 |
| 2 | Quanto tempo para desfazer? | 5 segundos (como no PRD) | RN02 |
| 3 | O que volta ao desfazer? | Tudo: dados, anexos, posição e lembretes | RN02, RN03 |
| 4 | Trocar de aba ou de pet durante o toast? | O toast continua e restaura no pet de origem | RN04 |
| 5 | Várias exclusões seguidas? | Só a última pode ser desfeita | RN05 |
| 6 | Registro que encerrou um agendamento? | Agendamento continua "Realizado" | RN06 |
| 7 | Lixeira para recuperar depois (MVP)? | Não; só o "Desfazer" de 5 s | RN09 |

## Pendências

1. Validar todas as decisões acima.
2. Avaliar se 5 s é suficiente para o Seu Valdi (leitura mais lenta). Alternativa: 8 s.
3. Diferença em relação ao protótipo: confirmar se o toast sobrevive à troca de aba e de pet.
