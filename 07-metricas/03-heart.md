> Projeto G2 · Gestão de Produtos Digitais & Analytics by Design · Aula 07 (05/12/2026) · AuCuidado

# Framework HEART aplicado ao AuCuidado

Nomes e siglas das métricas conforme a *Lista de Métricas – Product Management* da disciplina.

| | Objetivos | Sinais | Métricas |
|---|---|---|---|
| **Satisfação** (Happiness) | O tutor sente que o app conhece o pet dele e não empurra venda | Avaliação após usar o app e opiniões espontâneas | • NPS<br>• CSAT após recompra e após registro de vacina<br>• SUS ≥ 68 no teste<br>• Nota nas lojas de app e Reclame Aqui |
| **Engajamento** (Engagement) | Fazer o tutor voltar para registrar e acompanhar os cuidados do pet | Uso frequente do prontuário e resposta aos lembretes | • Taxa de engajamento (lembretes com ação / enviados)<br>• Uso médio por cliente<br>• Duração das sessões |
| **Adoção** (Adoption) | Fazer o tutor cadastrar o pet e ativar a recompra | Entrada de novos tutores e cadastros concluídos | • Número total de novos clientes<br>• Taxa de conversão por etapa do funil (cadastro)<br>• Taxa de ativação<br>• % de assinantes Premium (Plus) |
| **Retenção** (Retention) | Manter o tutor usando o app ao longo da vida do pet | Tutores que voltam e recompras que se repetem | • Usuários ativos (MAU)<br>• Taxa de retenção<br>• Taxa de Churn<br>• LTV |
| **Sucesso na tarefa** (Task Success) | Cadastrar o pet, registrar a vacina e confirmar a recompra sem ajuda | Tarefa concluída sem erro e no tempo esperado | • TSR (taxa de sucesso na tarefa) ≥ 90%<br>• TTR: cadastro ≤ 2 min<br>• Número de cliques: vacina ≤ 5, recompra ≤ 2<br>• UER e erros críticos = 0<br>• SEQ ao fim de cada tarefa |

## Ferramentas para medir
| Ferramenta | Uso no AuCuidado |
|---|---|
| **Mixpanel ou Amplitude** | Funis de cadastro e de recompra, retenção por coorte, NSM por espécie e fase de vida |
| **GA4** | Aquisição: de onde vêm os tutores e a taxa de indicação |
| **Microsoft Clarity** | Gravação de tela e heatmaps para achar atrito no cadastro e no registro de vacina |

## Eventos a instrumentar
`cadastro_iniciado` · `cadastro_concluido` · `passo_pulado` · `vacina_registrada` · `lembrete_enviado` · `lembrete_concluido` · `recompra_ativada` · `recompra_confirmada` · `recompra_pausada` · `recompra_cancelada` · `plus_assinado` · `convite_enviado`

> As metas numéricas de Sucesso na tarefa e Satisfação vêm das Metas de Usabilidade do grupo. As demais métricas ainda não têm alvo definido, porque dependem dos primeiros dados reais.
