> Projeto G2 · Personalização do relacionamento entre pet shops e tutores · Produto: **AuCuidado**

# Tokens: tabela de referência

Gerado de [tokens/tokens.json](tokens/tokens.json), que é a fonte. Se mudar um valor, mude no JSON e no CSS.

## Cores

| Token | Claro | Escuro | Uso |
|---|---|---|---|
| `brand-rosa` | `#F49CB8` | `#F49CB8` | Rosa do logo (A, i, gato e cachorro). Cor-mãe da marca: blocos grandes, ilustrações, fundos de destaque. Só decorativa sobre branco (2,0:1): nunca como cor de texto. Texto sobre ela em brand-tinta (6,8:1). |
| `brand-ceu` | `#8DD1F5` | `#8DD1F5` | Azul-céu do logo (u, d e a bolinha). Blocos, ilustrações, faixas. Só decorativa sobre branco (1,6:1). Texto sobre ela em brand-tinta (8,4:1). |
| `brand-lilas` | `#C4A8DC` | `#C4A8DC` | Lilás do logo (C, a e o novelo). Blocos, ilustrações, fundos de cards de marketing. Só decorativa sobre branco (2,1:1). Texto sobre ela em brand-tinta (6,6:1). |
| `brand-uva` | `#7B5DA8` | `#7B5DA8` | Roxo da assinatura "CUIDADO PARA PETS", da orelha e do nariz do cachorro. A cor de texto da marca em peças de marketing sobre branco (5,2:1). Fundo da versão negativa do logo. |
| `brand-pink` | `#E4508C` | `#E4508C` | Pink da coleira do cachorro. Detalhe pontual: um por peça, no máximo. Sobre branco só em elementos gráficos de 24px ou mais (3,5:1). |
| `brand-branco` | `#FCFCFC` | `#FCFCFC` | Fundo do logo. Fundo padrão das peças de marca. |
| `brand-tinta` | `#33254A` | `#33254A` | Roxo bem escuro, adicionado ao sistema (não está no logo) para texto sobre os pastéis e para a versão do logo em fundo escuro. Pastéis sobre ela passam de 6:1. |
| `surface-100` | `#FDFAFC` | `#1C1724` | Fundo de página e de tela do app. |
| `surface-200` | `#F6EEF6` | `#261F30` | Faixas e seções que precisam se separar do fundo, barra de navegação inferior. |
| `surface-raised` | `#FFFFFF` | `#2C2438` | Cards, campos de formulário, folhas (bottom sheets). |
| `line` | `#EADFEA` | `#3D3349` | Divisórias e borda de cards. Decorativa: não é a borda de um controle. |
| `line-strong` | `#9A8AA8` | `#8E7FA0` | Borda de campos e controles (3:1 sobre surface-raised nos dois temas). |
| `ink` | `#33254A` | `#F3EEF8` | Texto principal sobre surface-100, surface-200 e surface-raised (acima de 13:1 nos dois temas). |
| `ink-muted` | `#6A5A80` | `#C4B8D3` | Texto de apoio, legendas e metadados sobre surface-100, surface-200 e surface-raised (acima de 5,4:1 nos dois temas). |
| `primary` | `#6B4C9A` | `#C4A8DC` | Ação principal: fundo do botão primário, ícones ativos, links. Um uva um pouco mais escuro que o do logo, para aguentar texto pequeno. Como texto, sobre surface-100 e surface-raised (6,5:1 claro, 7,0:1 escuro). |
| `on-primary` | `#FFFFFF` | `#1C1724` | Texto e ícone sobre primary. |
| `primary-soft` | `#EFE7F7` | `#3A2E4D` | Fundo de tag e seleção na família lilás. Texto em primary por cima. |
| `accent` | `#C2306E` | `#F49CB8` | Acento pink (da coleira): recompra, compra e novidade. Versão mais escura no tema claro para servir como texto (5,1:1); no escuro vira o rosa do logo (7,3:1). |
| `on-accent` | `#FFFFFF` | `#1C1724` | Texto e ícone sobre accent. |
| `accent-soft` | `#FDEDF3` | `#4A2638` | Fundo de tag e aviso na família rosa. Texto em accent por cima. |
| `focus` | `#6B4C9A` | `#C4A8DC` | Anel de foco do teclado: 2px sólidos, 2px afastado do controle. Passa 3:1 sobre todas as superfícies. |
| `success` | `#2E7D5B` | `#7FD1A8` | Vacina em dia, compra confirmada. Verde adicionado ao sistema (o logo não tem verde). Sempre com ícone e palavra. |
| `warning` | `#8A5A00` | `#F2C14E` | Ração acabando, vacina vencendo nos próximos dias. Sempre com ícone e palavra. |
| `danger` | `#B4400F` | `#F4A27A` | Vacina atrasada, erro de formulário, ação destrutiva. Puxado para o laranja para não se confundir com o pink de accent. Sempre com ícone e palavra. |
| `info` | `#2B6F96` | `#8DD1F5` | Dicas e orientações neutras de cuidado. No tema escuro é o azul-céu do logo. |

## Tipografia

Famílias: **display** = Fredoka, Nunito, system-ui, sans-serif · **body** = Nunito Sans, Segoe UI, system-ui, sans-serif

| Estilo | Família | Tamanho / altura | Peso | Uso |
|---|---|---|---|---|
| `display-xl` | display | 40px / 44px | 700 | Abertura de tela de boas-vindas e capas. Uma vez por tela. |
| `display-lg` | display | 32px / 36px | 700 | Título de tela. |
| `title` | display | 22px / 28px | 600 | Título de seção e de card. |
| `subtitle` | display | 17px / 24px | 600 | Nome de item em listas e cards. |
| `overline` | display | 12px / 16px | 600 | Rótulos em caixa alta, como a assinatura do logo. Até 4 palavras. |
| `body-lg` | body | 17px / 26px | 400 | Orientações de cuidado e textos de leitura. |
| `body` | body | 15px / 22px | 400 | Texto padrão de interface. |
| `body-strong` | body | 15px / 22px | 700 | Ênfase dentro de texto, rótulo de botão. |
| `caption` | body | 13px / 18px | 400 | Metadados, datas e legendas. Sempre em ink-muted ou ink. |

## Espaçamento

| Token | Valor | Uso |
|---|---|---|
| `space-1` | 4px | Entre ícone e rótulo. |
| `space-2` | 8px | Dentro de tags, entre linhas de um mesmo grupo. |
| `space-3` | 12px | Entre campos de um formulário. |
| `space-4` | 16px | Margem lateral das telas do app e padding de cards. |
| `space-6` | 24px | Entre cards e entre blocos de uma seção. |
| `space-8` | 32px | Entre seções. |
| `space-12` | 48px | Respiro de telas de boas-vindas e peças de marketing. |

## Cantos

| Token | Valor | Uso |
|---|---|---|
| `radius-sm` | 10px | Campos de formulário e tags pequenas. |
| `radius-md` | 16px | Botões e itens de lista com fundo. |
| `radius-lg` | 24px | Cards, folhas e ícone do app. Cantos bem redondos, como as letras do logo. |
| `radius-pill` | 999px | Tags, chips de filtro e avatar do pet. |

## Sombra

| Token | Valor | Uso |
|---|---|---|
| `shadow-card` | 0 1px 2px rgba(51,37,74,0.06), 0 6px 16px rgba(51,37,74,0.07) | Cards e folhas sobre surface-100. Uma única elevação no sistema. |
