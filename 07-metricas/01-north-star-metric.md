> Projeto G2 · Gestão de Produtos Digitais & Analytics by Design · Aula 07 (05/12/2026) · AuCuidado

# North Star Metric do AuCuidado

## A métrica
> **Pets com cuidado em dia no mês**
> Número de pets cadastrados que tiveram pelo menos um cuidado concluído no app nos últimos 30 dias: vacina registrada, lembrete de remédio ou consulta cumprido, ou recompra confirmada.

## Por que essa métrica
| Critério de uma boa NSM | Como a métrica atende |
|---|---|
| **Valor real ao usuário** | Mede o que o tutor busca: o pet cuidado de acordo com o que ele precisa, sem esquecer nada |
| **Recorrência** | Só conta se o cuidado acontece todo mês, e não apenas no cadastro |
| **Crescimento** | Cresce com mais pets cadastrados e com mais cuidados registrados por pet |
| **Clareza** | Fácil de explicar para todos os times: "quantos pets estão em dia?" |
| **Simplicidade** | Um número só, contado por pet e não por tutor, coerente com o princípio "o pet é o centro" |

## Métricas inadequadas para o AuCuidado
| Métrica de vaidade | Por que não serve como NSM |
|---|---|
| Downloads do app | Não mostra se o pet está sendo cuidado |
| Pets cadastrados (total) | Cadastro feito e abandonado conta igual a cadastro ativo |
| Receita bruta mensal | É consequência; não mostra o valor entregue ao tutor |
| Visualizações de páginas | Volume de uso sem garantia de que o cuidado aconteceu |
| Notificações enviadas | Mede o esforço da marca, não a ação do tutor |

## Regra de cálculo
- **Numerador:** pets distintos com pelo menos 1 evento de cuidado concluído (`vacina_registrada`, `lembrete_concluido`, `recompra_confirmada`) nos últimos 30 dias.
- **Acompanhamento:** número absoluto por mês e % sobre os pets cadastrados.
- **Recortes:** espécie (cão × gato), fase de vida (filhote, adulto, idoso), região e plano (gratuito × Plus).

> Na lista de métricas da disciplina, a NSM é a métrica de **Direcionamento do produto**: alinha as prioridades de todos os times. Na lógica da aula, a NSM fica no tronco da árvore de métricas e conecta o valor para o tutor aos objetivos do negócio.
