# Grill-me · US03 Ver o histórico de saúde em um só lugar

História: [US03 Ver o historico de saude.md](US03%20Ver%20o%20historico%20de%20saude.md) · Testes: [US03 Ver o historico de saude.teste.md](US03%20Ver%20o%20historico%20de%20saude.teste.md)
Data: 04/12/2026 · Conduzido em formulários com a PM (Thays Soares)

## Contexto e base

- [PRD v2](../08-aucuidado-prd-v2.md): HU03, RF08, RF09, RF10, RM10, RN09 (nunca diagnosticar).
- Protótipo de 28/11: Resumo de saúde, filtros, bloco Agendado, lista por mês, linha do tempo de exames, formulários de consulta, exame e remédio, anexos (até 3 arquivos de 1 MB ou links), rascunho de registro.

## Decisões antes do grill (vindas do PRD v2 e das histórias anteriores)

- Vacina tem fluxo próprio (US04); excluir com "Desfazer" é a US05.
- Carteira compartilhável (QR ou PDF) está no roadmap.
- Troca de pet com rascunho guardado (US02, RN06).

## Rodada de perguntas e respostas

| # | Pergunta | Resposta | Vira |
|---|---|---|---|
| 1 | O que entra nesta história? | Ver o prontuário e criar e editar consulta, exame e remédio | Escopo, RN04 |
| 2 | Como mostrar o histórico ao veterinário? | Roadmap, como no PRD; na consulta, mostra a tela | Fora do escopo |
| 3 | Limites de anexos no MVP? | Até 5 arquivos de 10 MB (protótipo segue 3 de 1 MB) | RN09 |
| 4 | O que o Resumo de saúde mostra? | Como no protótipo | RN03, seção 3 |
| 5 | O app lembra de cada dose de remédio? | Só no MVP, com push; no protótipo, só o fim do tratamento | RN08 |
| 6 | Registros da clínica parceira podem ser editados? | Não; só acrescentar observação e ocultar | RN13 |
| 7 | Como fica uma lista longa? | Últimos 12 meses e "Ver anos anteriores" | RN01 |
| 8 | O app interpreta o resultado do exame? | Nunca | RN10 |

### Revisão com a PM (04/12/2026)

| # | Pergunta | Resposta | Vira |
|---|---|---|---|
| 9 | Onde ver e reexibir registros ocultos? | Filtro "Mostrar ocultos", com "Reexibir" | RN13 |
| 10 | Regras e textos propostos pelo agente estão ok? | Sim, aprovados | RN08, RN11, RN14, seção 5 |

História **aprovada** pela PM em 04/12/2026.

## Pendências

Itens 1 a 3 **resolvidos** na revisão. Fica em aberto só o item 4.

1. ~~Textos propostos pelo agente~~ (aprovados): campo obrigatório, data futura (consulta, exame, remédio), retorno antes da consulta, arquivo grande, formato inválido, limite de anexos, registro da clínica, lembrete "Fim do tratamento do [nome]", aviso "Converse com o veterinário do [nome] sobre este resultado."
2. ~~Regras propostas pelo agente~~ (aprovadas): RN08 (lembrete de fim de tratamento no protótipo); RN11 (um rascunho por pet); RN14 (pet somente leitura sem Registrar e Editar).
3. ~~Ocultar registro da clínica~~ — **resolvida**: filtro "Mostrar ocultos", com "Reexibir".
4. **Diferenças em relação ao protótipo de 28/11** (viram ajustes): a lista mostra todo o histórico, sem "Ver anos anteriores"; não há lembrete de fim de tratamento; não há aviso "Converse com o veterinário" no detalhe do exame.
