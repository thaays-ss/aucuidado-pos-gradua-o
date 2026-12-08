> Projeto G2 · Personalização do relacionamento entre pet shops e tutores · Produto: **AuCuidado**

# Prompt para o Claude Design: mockup do dashboard de métricas

**Data:** 05/12/2026
**Uso:** colar o prompt abaixo no Claude Design e anexar:
- Logo: `06-identidade-visual/logo/vetor/aucuidado-logo-v1.svg`
- Tokens: `06-identidade-visual/tokens/tokens.css`
- Opcional: `06-identidade-visual/04-guia-visual.md`

**Base:** Framework HEART e árvore de hipóteses do Grupo 2 (`03-heart.md`, `02-arvore-de-metricas.md`) e identidade visual (`06-identidade-visual`).

**Observações:**
- O coeficiente viral segue a fórmula do slide, que divide por 100. Por isso o resultado é um número de tutores (560), e não o fator K usual.
- TTR foi lido como "tempo para concluir a tarefa". Se o grupo definiu de outra forma, ajuste a seção 2 do prompt.
- Todos os números fictícios fecham entre si. Se algum for alterado, recalcule os que dependem dele.
- O pink (`accent`) fica restrito a recompra, Plus e LTV por recomendação, como pede o guia visual. O destaque geral fica no uva (`primary`).

---

```
Crie o MOCKUP de um dashboard executivo de produto para o AuCuidado, um app para tutores de pets (cuidado, saúde, prontuário, lembretes e recompra personalizada, com plano gratuito e plano Plus).

## 0. Aviso importante: isto é um mockup
- O dashboard é um MOCKUP para uma apresentação de aula do MBA (disciplina Gestão de Produtos Digitais, tema Analytics by Design). O produto ainda não existe e não há dados reais.
- TODOS os números são FICTÍCIOS e ilustrativos, criados só para demonstrar o desenho das métricas.
- Mostre isso de forma visível: um selo fixo no cabeçalho "Mockup · dados fictícios" e uma nota no rodapé: "Valores simulados para fins acadêmicos. Não representam dados reais do AuCuidado."
- A banca é formada por professores doutores e especialistas de mercado.

## 1. Objetivo e narrativa
North Star (no topo, em destaque): "Manter o tutor como cliente ao longo da vida do pet".
O dashboard segue a árvore de hipóteses do produto, uma seção por hipótese, nesta ordem de leitura (esquerda → direita, cima → baixo):
1. Aquisição e cadastro: "Se o cadastro do pet for rápido e sem erros, haverá mais tutores que chegam, inclusive por convite, e cada tutor vai custar menos."
2. Engajamento e indicação: "Se registrar um cuidado for fácil e os lembretes forem feitos para cada pet, o tutor vai registrar o primeiro cuidado, agir sobre o lembrete, voltar ao app e indicar a novos tutores."
3. Monetização: "Se a indicação de produtos for personalizada, o tutor vai comprar mais e haverá mais chances de assinar o Plus."
4. Satisfação e retenção: "Se o tutor sair satisfeito de cada cuidado e de cada recompra, ele vai seguir usando o app ao longo da vida do pet, recomendá-lo e não cancelar."
Cada seção mostra a hipótese em uma linha curta e uma tag com a dimensão HEART correspondente (Satisfação, Engajamento, Adoção, Retenção, Execução de tarefas).

## 2. Regras de métricas (OBRIGATÓRIAS)
Use SOMENTE as métricas abaixo, com estes nomes e estas fórmulas. Não crie métricas novas. Mostre a fórmula em um tooltip "ⓘ" em cada KPI.

Aquisição e cadastro (HEART: Adoção + Execução de tarefas)
- Número total de novos clientes
- CAC = investimento em aquisição / novos clientes
- Taxa de conversão por etapa do funil = cadastro concluído / cadastro iniciado
- Taxa de ativação = novos clientes que ativaram a recompra / novos clientes
- TSR (taxa de sucesso da tarefa), TTR (tempo para concluir a tarefa) e UER (taxa de erro do usuário), no cadastro do pet
  Justificativa: "Cadastro é o primeiro atrito." / "Medir a atratividade do negócio."

Engajamento e indicação (HEART: Engajamento)
- Taxa de engajamento = lembretes com ação / lembretes enviados
- Uso médio por cliente (sessões/mês)
- Usuários ativos: DAU / WAU / MAU
- Coeficiente viral = (nº de usuários × média de recomendações por usuário × média da conversão das recomendações em %) / 100
- Top Performing Advocates = nº de clientes com comportamento de advogado da marca

Monetização (HEART: Adoção)
- % de assinantes Plus = assinantes / total de clientes
- ARPU = receita no período / nº de clientes no período
- Lucro Bruto = receita líquida – custos variáveis
- LTV por origem = ticket médio × média de pagamentos (comparar "por recomendação" vs. "demais canais")

Satisfação e retenção (HEART: Satisfação + Retenção)
- NPS e CSAT após recompra e após registro de vacina
- Nota nas lojas de app e no Reclame Aqui
- Taxa de retenção = (total de clientes no período – novos clientes no período) / clientes no início do período
- Taxa de churn = contas canceladas no período / clientes no início do período
- LTV

## 3. Dados fictícios (use exatamente estes valores; período: nov/2026; série: jun–nov/2026)
- Clientes no início do período: 10.000 | Novos clientes: 2.000 | Total no fim: 11.200 | Cancelamentos: 800
- Retenção: (11.200 – 2.000) / 10.000 = 92% | Churn: 800 / 10.000 = 8%
- Funil de cadastro: iniciado 3.200 → concluído 2.000 (62,5%) → recompra ativada 900 (45% de ativação)
- CAC: R$ 60.000 / 2.000 = R$ 30,00
- Cadastro do pet: TSR 87% | TTR 3min40s (meta ≤ 4min) | UER 6%
- DAU 1.400 | WAU 4.200 | MAU 8.400 (stickiness DAU/MAU = 16,7%)
- Lembretes enviados 30.000 | com ação 12.600 → engajamento 42% | Uso médio: 6,2 sessões/cliente/mês
- Coeficiente viral: (11.200 × 0,5 × 10) / 100 = 560 novos tutores vindos de indicação
- Top Performing Advocates: 620 tutores
- Assinantes Plus: 1.344 (12%)
- Receita líquida R$ 470.400 | ARPU R$ 42,00 | Custos variáveis R$ 282.240 | Lucro bruto R$ 188.160 (margem 40%)
- LTV por recomendação: R$ 92 × 9,0 = R$ 828 | LTV demais canais: R$ 85 × 6,0 = R$ 510
- NPS 52 | CSAT pós-recompra 4,4/5 | CSAT pós-vacina 4,6/5 | Lojas 4,6★ | Reclame Aqui 8,1
- Séries jun→nov: MAU 5.900 / 6.400 / 6.900 / 7.400 / 7.900 / 8.400
                  Churn % 10,5 / 10,1 / 9,6 / 9,0 / 8,6 / 8,0
                  Assinantes Plus % 7,5 / 8,4 / 9,2 / 10,1 / 11,0 / 12,0

## 4. Gráficos (um tipo por pergunta)
- Funil de cadastro: barras horizontais decrescentes alinhadas à esquerda, com a % de conversão entre as etapas (sem funil 3D).
- TSR / TTR / UER: três KPIs lado a lado, cada um com uma barra de meta (bullet chart).
- MAU, churn e % Plus no tempo: gráficos de linha com o mesmo eixo X (jun–nov), alinhados em coluna.
- DAU/WAU/MAU: barras simples com a stickiness como anotação.
- LTV por recomendação vs. demais canais: duas barras horizontais.
- Lucro bruto: cascata (receita líquida → custos variáveis → lucro bruto).
- Satisfação: KPIs numéricos grandes (NPS, CSAT), sem gauge e sem pizza.
- Cada gráfico tem um título ativo que responde a uma pergunta (ex.: "Indicação gera LTV 62% maior").

## 5. Regras de Gestalt (aplicar em todo o layout)
- Proximidade: KPIs da mesma hipótese ficam juntos (espaço interno 8–12px) e as seções ficam separadas por mais espaço (32–48px). O espaço separa os grupos; não use linhas divisórias.
- Região comum: cada hipótese fica dentro de um card com fundo próprio (ver a seção 6), sem bordas pesadas.
- Similaridade: a mesma cor e o mesmo formato sempre têm o mesmo significado. Todos os KPIs usam o mesmo componente: rótulo, valor grande, variação e fórmula.
- Continuidade: os gráficos de tempo compartilham o eixo X e ficam alinhados, e o funil corre da esquerda para a direita, seguindo a jornada do tutor.
- Fechamento: gráficos sem moldura, com grade horizontal muito leve ou nenhuma, eixos mínimos e rótulos diretos nas séries no lugar de legenda.
- Figura-fundo: o dado principal em cor forte e o contexto (metas, meses anteriores, comparações) em cinza-lilás claro.
- Conectividade: conectores finos entre as etapas do funil e entre as barras da cascata, para mostrar a sequência.
- Pregnância/simplicidade: nada de 3D, gradientes, sombras pesadas, pizzas com muitas fatias ou ícones decorativos. Alta razão dado-tinta.

## 6. Identidade visual do AuCuidado (seguir à risca)
Personalidade: acolhedora mas confiável, prática, calma e nunca alarmista. "A brincadeira mora no visual; a confiança mora no texto." Em informação de dados, a leitura vem primeiro: cor e ilustração ficam em volta, nunca por cima do dado.

Cores (tokens do tema claro):
- Marca: --brand-rosa #F49CB8 · --brand-ceu #8DD1F5 · --brand-lilas #C4A8DC · --brand-uva #7B5DA8 · --brand-pink #E4508C · --brand-branco #FCFCFC · --brand-tinta #33254A
- Interface: --surface-100 #FDFAFC (fundo da página) · --surface-200 #F6EEF6 (faixas) · --surface-raised #FFFFFF (cards) · --line #EADFEA · --line-strong #9A8AA8 · --ink #33254A (texto) · --ink-muted #6A5A80 (texto de apoio) · --primary #6B4C9A · --primary-soft #EFE7F7 · --accent #C2306E · --accent-soft #FDEDF3
- Estados: --success #2E7D5B · --warning #8A5A00 · --danger #B4400F · --info #2B6F96

Como aplicar as cores nos gráficos:
- Série principal / dado em destaque: --primary (#6B4C9A).
- Contexto, metas e comparação: --line-strong (#9A8AA8) ou --line.
- --accent (pink) SÓ para dados de compra, recompra e Plus (ex.: % Plus, ativação da recompra, LTV por recomendação). Um destaque pink por bloco, no máximo.
- Pastéis (rosa, céu, lilás) NUNCA como texto nem como linha fina de gráfico (contraste baixo). Use os pastéis só como fundo suave dos cards de hipótese, em proporção parecida (ex.: Aquisição = céu claro, Engajamento = lilás claro, Monetização = rosa claro, Satisfação/retenção = --primary-soft). Texto sobre pastel sempre em --brand-tinta.
- Variação positiva/negativa em --success / --danger, SEMPRE com ícone (▲▼ ou Lucide) e palavra. Nunca só cor. O danger é laranja-tijolo, para não ser confundido com o pink.
- Proporção geral: ~60% branco e neutros claros, ~30% pastéis, ~10% uva/tinta/pink.
- Proibido: pastel sobre pastel, branco sobre pastel, pink como texto pequeno, colorir palavras de títulos alternando rosa/céu/lilás (isso é exclusivo do logo).

Tipografia (Google Fonts):
- Fredoka (600/700) para títulos, números grandes dos KPIs e tags overline.
- Nunito Sans (400/600/700) para rótulos, eixos, tooltips e texto.
- Escala: display-lg 32px (valor dos KPIs), title 22px (título da seção), subtitle 17px (título do gráfico), body 15px, caption 13px (eixos, fórmulas, notas), overline 12px em caixa alta com espaçamento 0,1em (tags HEART e selo "MOCKUP · DADOS FICTÍCIOS").
- Títulos em frase normal, nunca em caixa alta. Números no formato brasileiro: R$ 1.234,56 · 12,5% · 07/11/2026.

Forma e espaço:
- Grade de 4px (espaços de 4, 8, 12, 16, 24, 32 e 48px).
- Cantos arredondados: radius-lg 24px nos cards, radius-md 16px em blocos internos, radius-pill nas tags.
- Uma única sombra suave nos cards: 0 1px 2px rgba(51,37,74,0.06), 0 6px 16px rgba(51,37,74,0.07). A hierarquia vem do fundo e do espaço, não de camadas de sombra.
- Ícones Lucide em traço de 2px, cantos arredondados, herdando a cor do texto. Sem emoji.
- Contraste mínimo de 4,5:1 para texto e de 3:1 para elementos gráficos.

Marca:
- Logo AuCuidado no canto superior esquerdo (arquivo anexado: aucuidado-logo-v1.svg). Se o arquivo não estiver disponível, escreva "AuCuidado" em Fredoka 700 na cor --brand-uva, sem imitar as cores do logo.
- Escreva sempre "AuCuidado" (uma palavra, A e C maiúsculos).
- Pode haver um elemento gráfico solto e discreto da marca (novelo ou bolinha em pastel) no cabeçalho, sem competir com os dados.

## 7. Layout
- Proporção 16:9, para projeção em sala; leitura em Z.
- Cabeçalho: logo, North Star, período (nov/2026) e selo "Mockup · dados fictícios".
- Linha 1: 4 KPIs-resumo (novos clientes, MAU, retenção, ARPU).
- Abaixo: 4 cards de hipótese em grade 2×2, na ordem da seção 1.
- Rodapé: "Fonte: Framework HEART e árvore de hipóteses do Grupo 2 (Gestão de Produtos Digitais). Valores simulados para fins acadêmicos."
```
