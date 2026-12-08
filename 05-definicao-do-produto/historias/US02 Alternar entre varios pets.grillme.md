# Grill-me · US02 Alternar entre vários pets

História: [US02 Alternar entre varios pets.md](US02%20Alternar%20entre%20varios%20pets.md) · Testes: [US02 Alternar entre varios pets.teste.md](US02%20Alternar%20entre%20varios%20pets.teste.md)
Data: 04/12/2026 · Conduzido em formulários com a PM (Thays Soares)

## Contexto e base

- [PRD v2](../08-aucuidado-prd-v2.md): HU02, RF06, RM08, AJ01, seção 4 (planos), CA05 do PRD 06.
- Protótipo de 28/11: seletor no topo ("Trocar de pet…"), folha "Seus pets", tela "Qual pet você quer acessar?", sino com contador somado, troca automática ao tocar em lembrete de outro pet, paywall do Plus a partir do 2º pet.

## Decisões antes do grill (vindas do PRD v2)

- Seletor no topo, que mantém a aba atual.
- Lembretes somados entre os pets.
- Mais de um pet é recurso do Plus no MVP; liberado no teste.

## Rodada de perguntas e respostas

| # | Pergunta | Resposta | Vira |
|---|---|---|---|
| 1 | Existe limite de pets? | Até 10 pets | RN05 |
| 2 | Pet morreu ou foi doado: o que fazer? | Arquivar (reversível) ou excluir (com confirmação); recompras canceladas | RN07, RN10 |
| 3 | Downgrade do Plus com 3 pets (MVP)? | Escolhe 1 ativo; os outros ficam só leitura, nada apagado | RN12 |
| 4 | Troca de pet no meio de um formulário? | Guarda o rascunho no pet de origem e troca | RN06 |
| 5 | Arquivados contam no limite? | **Contam** (diferente da recomendação) | RN05 |
| 6 | Ordem no seletor? | Ordem de cadastro, com contador por pet | RN01 |
| 7 | Pet selecionado ao abrir o app? | O último usado | RN03 |
| 8 | Arquivar pergunta o motivo? | Sim, opcional e acolhedor; "Faleceu" encerra lembretes e ofertas | RN08 |

### Revisão com a PM (04/12/2026)

| # | Pergunta | Resposta | Vira |
|---|---|---|---|
| 9 | Liberar espaço só excluindo (apaga histórico)? | Mantém assim | RN05 |
| 10 | Agendamentos futuros do pet arquivado? | Cancela e avisa | RN07 |
| 11 | Regras e textos propostos pelo agente estão ok? | Sim, aprovados | RN03, RN09, RN13, seção 5 |

História **aprovada** pela PM em 04/12/2026.

## Pendências

1. ~~Regras propostas pelo agente (RN03, RN09, RN13)~~ — **resolvida**.
2. ~~Textos propostos pelo agente~~ — **resolvida**.
3. ~~Agendamentos futuros do pet arquivado~~ — **resolvida**: cancela e avisa.
4. ~~Limite contando arquivados~~ — **resolvida**: mantém.
5. **Diferenças em relação ao protótipo de 28/11** (viram ajustes): não existem Gerenciar pet, arquivar, excluir, "Pets arquivados", limite de pets nem contador por pet na folha "Seus pets".
