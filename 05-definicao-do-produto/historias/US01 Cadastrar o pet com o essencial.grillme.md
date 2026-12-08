# Grill-me · US01 Cadastrar o pet com o essencial

História: [US01 Cadastrar o pet com o essencial.md](US01%20Cadastrar%20o%20pet%20com%20o%20essencial.md) · Testes: [US01 Cadastrar o pet com o essencial.teste.md](US01%20Cadastrar%20o%20pet%20com%20o%20essencial.teste.md)
Data: 04/12/2026 · Conduzido em formulários com a PM (Thays Soares)

## Contexto e base

- [PRD v2](../08-aucuidado-prd-v2.md): HU01, RF01 a RF04, AJ02, AJ05, CA01, CA14, RN01 a RN03.
- Protótipo de 28/11: cadastro em 8 passos, "Pular" só no último passo, rascunho salvo, validações com as mensagens citadas na história.

## Decisões antes do grill (vindas do PRD v2)

- 8 passos; os passos 1 a 4 são obrigatórios e os passos 5 a 8, opcionais.
- Meta de concluir o caminho mínimo em até 2 minutos, sem ajuda.
- Rascunho salvo e oferta de continuar.
- Tudo liberado no teste do protótipo.

## Rodada de perguntas e respostas

| # | Pergunta | Resposta | Vira |
|---|---|---|---|
| 1 | Como funciona o "Pular" nos passos 5 a 8? | "Pular" vai ao próximo passo; "Completar depois" vai direto ao Perfil pronto | RN03 |
| 2 | O consentimento entra nesta história? | Sim, como porta de entrada; a LGPD completa fica na US15 | RN01 |
| 3 | Quais são os 3 primeiros cuidados com o perfil incompleto? | Um deles convida a completar o passo pulado | RN08 |
| 4 | A raça é obrigatória para todas as espécies? | Só para cão e gato; demais com "Não sei" | RN04 |
| 5 | E um pet com o mesmo nome de outro? | Permite, com aviso | RN10 |
| 6 | "Começar de novo" com rascunho existente? | Pede confirmação e apaga; o rascunho não expira | RN06, RN11 |
| 7 | Quando some o aviso "Complete o perfil"? | Ao completar, ou dispensado por 7 dias com "Agora não" | RN09 |
| 8 | "Voltar" mantém o que foi preenchido? | Sim; trocar a espécie limpa raça, peso e vacinas, com aviso | RN12 |

### Revisão com a PM (04/12/2026)

| # | Pergunta | Resposta | Vira |
|---|---|---|---|
| 9 | "Informar depois" no passo 7 conta como respondido? | Não conta; o aviso continua | RN09 |
| 10 | Recusa do consentimento: voltar às Boas-vindas ou ficar na tela? | Voltar às Boas-vindas | RN01 |
| 11 | Textos propostos pelo agente estão ok? | Sim, aprovados | Seção 5 da história |

História **aprovada** pela PM em 04/12/2026.

## Pendências

1. ~~Textos propostos pelo agente~~ — **resolvida** (aprovados na revisão).
2. **Diferenças em relação ao protótipo de 28/11** (viram ajustes no protótipo):
   - "Pular" só existe no último passo (já previsto no AJ02).
   - Não existe "Completar depois" (novo ajuste).
   - A raça é obrigatória para todas as espécies (novo ajuste: tornar opcional para ave, peixe e outros).
   - Não há aviso de nome repetido nem de troca de espécie.
   - O aviso "Complete o perfil" não existe (já previsto no AJ05).
   - Recusar o consentimento mostra a mensagem e fica na tela; deve voltar às Boas-vindas (novo ajuste).
3. ~~"Informar depois" conta como respondido?~~ — **resolvida**: não conta.
4. ~~Recusa do consentimento~~ — **resolvida**: volta às Boas-vindas.
