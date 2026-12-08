> Projeto G2 · Personalização do relacionamento entre pet shops e tutores

# Etapa 4: Ideação

## Objetivo da etapa
Gerar soluções para as dores e oportunidades das jornadas, sem filtrar ainda.

## O que fizemos
Três rodadas, seguindo as técnicas da Aula 03:

| Rodada | Técnica | Resultado |
|---|---|---|
| 1 | Geração individual, uma ideia por post-it | 22 ideias em 4 grupos: Comunicação, Gestão de atendimento, Produto e Funcionalidades |
| 2 | Mash-up (2 ideias → 1 nova) | 3 ideias novas: cadastro com histórico médico, recomendação de ração pelo cadastro e recomendação de vacinas e campanhas |
| 3 | "E se…?" | 3 riscos com solução: cadastro mal feito, ração em falta e notificações desativadas |

Detalhe: [01-ideias-agrupadas.md](01-ideias-agrupadas.md)

## Primeiros padrões
- **Recompra e assinatura** aparecem em quase todos os grupos e servem às duas personas.
- **Cadastro com histórico médico + carteira digital do pet** é a base de dados para personalizar pela história do pet. É a ideia que mais conversa com a pergunta norteadora.
- Há ideias de **captação offline** (agropecuárias, campanhas de bairro), pensadas para o perfil do Seu Valdi.
- Uma ideia se diferencia explicitamente da Petlove: plataforma que conecta saúde e compras **sem empurrar venda**, o que responde à quebra de confiança relatada pelo Manoel.

- **O maior risco é o cadastro mal feito.** O grupo já propôs a resposta: campos obrigatórios, validação em Python e enriquecimento da base.

## Camada de dados (Analytics by Design)
| Dado coletado | Uso no produto |
|---|---|
| Cadastro do pet (idade, porte, raça, saúde) | Segmentação e recomendações por fase de vida |
| Histórico de compras e frequência | Previsão de recompra |
| Histórico médico e exames | Lembretes de saúde e recomendação com explicação do porquê |
| Respostas aos disparos ("como está o pet?") | Atualização do cadastro e novos dados para o ciclo |

## O que levamos para a próxima etapa
As ideias vão para a matriz **Impacto × Esforço** e o sequenciador, em [05-definicao-do-produto](../05-definicao-do-produto/README.md).
