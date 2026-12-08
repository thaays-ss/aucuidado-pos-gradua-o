> Projeto G2 · Gestão de Produtos Digitais & Analytics by Design · Aula 07 (05/12/2026) · AuCuidado

# Árvore de Métricas do AuCuidado

## Estrutura
Nomes e siglas conforme a *Lista de Métricas – Product Management* da disciplina.

```
OBJETIVO (raiz)
Manter o tutor como cliente ao longo de toda a vida do pet
│
└── NSM (tronco): Pets com cuidado em dia no mês
    │
    ├── TRAZER (aquisição)
    │   │  Hipótese: se o cadastro do pet for rápido e sem erro, mais tutores que chegam,
    │   │  inclusive por convite, vão concluí-lo, e cada novo tutor vai custar menos.
    │   ├── Número total de novos clientes
    │   ├── Coeficiente viral (indicação entre tutores)
    │   ├── CAC (custo de aquisição de clientes)
    │   └── Taxa de conversão por etapa do funil (cadastro iniciado → concluído)
    │       ├── TTR: tempo para cadastrar o primeiro pet
    │       └── Erros críticos no cadastro
    │
    ├── ENGAJAR (cuidado)
    │   │  Hipótese: se registrar um cuidado for fácil e os lembretes forem feitos para cada pet,
    │   │  o tutor vai registrar o 1º cuidado, agir sobre os lembretes, voltar ao app e indicá-lo.
    │   ├── Taxa de engajamento: lembretes com ação / lembretes enviados
    │   ├── Uso médio por cliente
    │   ├── Taxa de indicação (Indique e ganhe)
    │   └── Taxa de ativação: tutores que registraram o 1º cuidado
    │       └── Número de cliques para registrar uma vacina
    │
    ├── RENTABILIZAR (receita)
    │   │  Hipótese: se confirmar a recompra for fácil e as recomendações seguirem o perfil do pet,
    │   │  o tutor vai gastar mais, comprar outras categorias e assinar o Plus,
    │   │  e vai valer mais do que custou para chegar.
    │   ├── Ticket médio (ATV) e ARPU
    │   ├── % de cross sell (ração → antipulgas, vermífugo…)
    │   ├── % de assinantes Premium (plano Plus) e MRR do Plus
    │   └── LTV e LTV/CAC
    │       └── Número de cliques para confirmar uma recompra
    │
    └── MANTER (retenção)
        │  Hipótese: se o tutor sair satisfeito de cada cuidado e de cada recompra,
        │  ele vai seguir usando o app ao longo da vida do pet, recomendá-lo e não cancelar.
        ├── Usuários ativos (MAU)
        ├── Taxa de retenção
        ├── Taxa de Churn
        └── NPS e CSAT
```

## Hipóteses de cada galho
Como no exemplo do Open Finance da aula, cada galho parte de uma hipótese. A parte do **"se"** é medida pelas métricas operacionais (a alavanca) e a parte do **"então"** pelas métricas de impacto (o resultado). Assim, toda métrica do galho testa um pedaço da hipótese, e nada da hipótese fica sem métrica.

| Galho | Hipótese | Justificativa | "Se…" medido por | "Então…" medido por |
|---|---|---|---|---|
| **Trazer** | Se o cadastro do pet for rápido e sem erro, mais tutores que chegam, inclusive por convite, vão concluí-lo, e cada novo tutor vai custar menos. | O cadastro é o primeiro atrito: na ideação, "cadastro mal feito" foi o maior risco apontado, e a meta de usabilidade é cadastrar em até 2 min. A indicação vem do objetivo de negócio "Trazer", e o Indique e ganhe já é prática da Petlove. | TTR do cadastro · Erros críticos no cadastro · Taxa de conversão do cadastro | Número total de novos clientes · Coeficiente viral · CAC |
| **Engajar** | Se registrar um cuidado for fácil e os lembretes forem feitos para cada pet, o tutor vai registrar o primeiro cuidado, agir sobre os lembretes, voltar ao app e indicá-lo a outros tutores. | Os 3 entrevistados cadastrariam idade, peso e histórico de saúde do pet em troca de recomendações. A confiança vem de explicar o porquê "sem terrorismo" (Thaís). E nenhum concorrente personaliza pela história do pet: esse é o diferencial que faz o tutor voltar e indicar. | Número de cliques para registrar uma vacina | Taxa de ativação · Taxa de engajamento · Uso médio por cliente · Taxa de indicação (Indique e ganhe) |
| **Rentabilizar** | Se confirmar a recompra for fácil e as recomendações seguirem o perfil do pet, o tutor vai gastar mais, comprar outras categorias e assinar o Plus, e vai valer mais do que custou para chegar. | Os 3 entrevistados acham útil a recompra sugerida, e nas duas jornadas o momento crítico é a Evasão, quando a ração acaba. Como recompra com 10% OFF já é padrão no mercado, o ganho vem de recomendar outras categorias pelo perfil do pet (suposição da Matriz CSD) e do plano Plus. | Número de cliques para confirmar uma recompra | Ticket médio (ATV) e ARPU · % de cross sell · % de assinantes Premium e MRR · LTV e LTV/CAC |
| **Manter** | Se o tutor sair satisfeito de cada cuidado e de cada recompra, ele vai seguir usando o app ao longo da vida do pet, recomendá-lo e não cancelar. | O objetivo é manter o tutor por toda a vida do pet, e 2 dos 3 pets entrevistados são idosos, com cuidado constante. A confiança se perde num único momento ruim: a cirurgia sugerida para o Lucky fez o Manoel desconfiar ("ja tentaram operar o coração dele mas haviam outros métodos"). Por isso a satisfação é medida a cada cuidado. | CSAT após a recompra e após o registro de vacina | Usuários ativos (MAU) · Taxa de retenção · Taxa de Churn · NPS |

## Os 5 passos aplicados
| Passo | No AuCuidado |
|---|---|
| 1. Objetivo principal | Manter o tutor ao longo da vida do pet, que é o objetivo **Manter** definido na descoberta |
| 2. Métricas de impacto | NSM, mais LTV, Taxa de retenção, Coeficiente viral e Ticket médio |
| 3. Métricas operacionais | TTR, Número de cliques, Taxa de engajamento, Taxa de ativação, Erros críticos |
| 4. Validar com o time | Conferir com o grupo se cada galho é mensurável no protótipo e no produto |
| 5. Monitorar e ajustar | Medir no teste de usabilidade e revisar a árvore com dados reais |

## Regras de cálculo (fórmulas da lista da disciplina)
| Métrica | Sigla | Como medir |
|---|---|---|
| Número total de novos clientes | – | Novos tutores / período |
| Coeficiente viral | – | (Nº de usuários × média de indicações por usuário × média de conversão das indicações) / 100 |
| Custo de aquisição de clientes | CAC | (Salários + investimento em mídia + investimento em ferramentas) / clientes adquiridos no período |
| Taxa de conversão por etapa do funil | – | Usuários na etapa 2 / usuários na etapa 1 (ex.: cadastros concluídos / iniciados) |
| Taxa de ativação | – | % de tutores que registraram o primeiro cuidado do pet (a proposta de valor) |
| Taxa de engajamento | – | Lembretes com ação ("feito", "agendado") / lembretes enviados |
| Uso médio por cliente | – | Nº de acessos do tutor / período |
| Taxa de indicação (Indique e ganhe) | – | Tutores que enviaram pelo menos 1 convite no período / tutores ativos no período |
| Ticket médio | ATV | Total faturado no período / clientes que compraram no período |
| Receita média por usuário | ARPU | Receita no período / nº de clientes no período |
| % de cross sell | – | Tutores que compraram ração **e** outro item / tutores que compraram ração |
| % de assinantes Premium | – | Assinantes Plus / total de usuários |
| Receita recorrente mensal | MRR | Ticket médio do Plus × nº de assinaturas no mês |
| Lifetime value | LTV | Ticket médio × média de pagamentos |
| Relação LTV/CAC | LTV/CAC | LTV / CAC |
| Usuários ativos | MAU | Usuários ativos / mês |
| Taxa de retenção | – | (Clientes no período − novos clientes no período) / clientes no início do período |
| Taxa de Churn | – | Clientes que cancelaram no período / clientes no início do período |
| Net Promoter Score | NPS | % promotores − % detratores |
| Customer Satisfaction Score | CSAT | Satisfeitos e muito satisfeitos / total de respostas |
| Taxa de Tempo de tarefa | TTR | Soma dos segundos de cada usuário na tarefa / total de usuários |
| Número de cliques | – | Toques para concluir a tarefa |
| Erros críticos | – | Erros que impedem concluir a tarefa ou exigem ajuda |

## Leitura
- **O galho de Engajar é o que move a NSM.** Se o lembrete não vira ação, o pet não fica "em dia".
- **Rentabilizar depende de confiança.** A recompra só cresce se o tutor sentir que não está sendo empurrado a comprar (fala do Manoel na pesquisa). Por isso, recompras pausadas e canceladas entram no cálculo do Churn, como alerta.
- **As folhas vêm das metas de usabilidade:** cadastro em até 2 min (TTR), vacina em até 5 toques e recompra em até 2 toques (Número de cliques).
- **LTV/CAC é o teste de saúde do negócio:** o crescimento só é sustentável se cada tutor gerar mais valor do que custou para chegar.
