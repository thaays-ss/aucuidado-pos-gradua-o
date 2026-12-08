# Grill-me · US04 Registrar uma vacina em poucos toques

História: [US04 Registrar uma vacina.md](US04%20Registrar%20uma%20vacina.md) · Testes: [US04 Registrar uma vacina.teste.md](US04%20Registrar%20uma%20vacina.teste.md)
Data: 04/12/2026 · Conduzido em formulários com a PM (Thays Soares)

## Contexto e base

- [PRD v2](../08-aucuidado-prd-v2.md): HU04, RF07, RF09 a RF11, RF19, RN04, meta "≤ 5 toques para registrar uma vacina a partir da home".
- Protótipo de 28/11: atalho no Início; lista de vacinas por espécie; próxima dose em +1 ano; preço de referência; avisos "Essa vacina já está registrada" e "Já existe um agendamento de X" com "Registrar e encerrar agendamento"; foto da carteirinha (Plus) com leitura simulada, só cão e gato.

## Decisões antes do grill

- Consulta, exame e remédio ficam na US03; excluir com "Desfazer", na US05.
- Tudo liberado no teste; foto da carteirinha é do Plus no MVP.

## Rodada de perguntas e respostas

| # | Pergunta | Resposta | Vira |
|---|---|---|---|
| 1 | Qual é o caminho mínimo? | Data padrão hoje: 3 toques | RN01 |
| 2 | Próxima dose para filhotes? | Série de 3 doses com 21 dias (V10 e V4), depois +1 ano | RN03 |
| 3 | Vacina que já existe? | Mesma data bloqueia; outra data é dose nova | RN05 |
| 4 | Foto da carteirinha no MVP? | Leitura automática com conferência obrigatória | RN08, RN11 |
| 5 | Registrar vacina que tem agendamento? | Oferece encerrar o agendamento (como no protótipo) | RN06 |
| 6 | Ave, peixe e outros? | "Outra vacina" com próxima dose manual | RN02 |
| 7 | Foto ilegível? | Aviso, "Tirar outra foto" ou "Registrar à mão"; foto não salva | RN09 |
| 8 | O que acontece depois de salvar? | Volta à origem com confirmação; lembrete "Em dia" | RN07 |

### Revisão com a PM (04/12/2026)

| # | Pergunta | Resposta | Vira |
|---|---|---|---|
| 9 | Regras e textos propostos pelo agente estão ok? | Sim, aprovados | RN10, seção 5 |

História **aprovada** pela PM em 04/12/2026.

## Pendências

Itens 2 e 3 **resolvidos** na revisão. Ficam em aberto os itens 1 e 4.

1. **Validação veterinária** da série de filhote (3 doses, 21 dias) e do reforço anual. Herdada do PRD.
2. ~~Textos propostos pelo agente~~ (aprovados): vacina não escolhida, "Outra vacina" sem nome, foto ilegível, espécie sem suporte, confirmação "V10 do Thor registrada. Próxima dose em MM/AAAA." O texto de duplicidade ganhou "nesta data".
3. ~~Regra proposta pelo agente~~ (aprovada): RN10, itens lidos na foto passam pelas mesmas validações e ficam marcados se tiverem erro.
4. **Diferenças em relação ao protótipo de 28/11** (viram ajustes): data não vem como hoje por padrão; próxima dose sempre +1 ano, sem série de filhote; duplicidade avisa em qualquer data; não há caminho para foto ilegível; a foto não fica anexada.
