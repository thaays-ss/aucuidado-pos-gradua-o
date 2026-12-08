> Projeto G2 · Personalização do relacionamento entre pet shops e tutores · Produto: **AuCuidado**

# Guia visual

O AuCuidado é um app para tutores com rotina corrida que querem cuidar do pet de acordo com o que ele realmente precisa. A marca tem que transmitir duas coisas ao mesmo tempo: **carinho e leveza** (é sobre o bicho da família) e **confiança** (é sobre saúde). O logo colorido, com o gato e o cachorro brincando dentro das letras, cuida do carinho. O texto claro e as informações bem organizadas cuidam da confiança.

Este manual é a base para tudo o que for construído daqui em diante: telas do app, protótipos, apresentações, posts e peças impressas. Comece por [Essência da marca](01-essencia-da-marca.md), [Logotipo](02-logotipo.md) e [Voz e tom](03-voz-e-tom.md); as regras visuais estão abaixo. Os valores exatos de cada token estão em [tokens/tokens.json](tokens/tokens.json) e [tokens/tokens.css](tokens/tokens.css).

> **Status: versão 1, rascunho (07/11/2026).** As cores foram extraídas do logo versão 1 (rosa, azul-céu e lilás). Tipografia, componentes e regras são uma proposta inicial do time, a validar.

## Princípios

1. **O pet é o centro.** Toda tela e toda peça fala de um pet específico ("a Luna", "o Thor"), com espécie, idade e saúde. Nada de "seu animal de estimação". Cães e gatos aparecem com o mesmo peso.
2. **Calma, não urgência.** O tutor já vive correndo. A marca organiza, não pressiona. Alertas existem, mas sem alarme nem bronca.
3. **Cor na forma, clareza no texto.** Rosa, céu e lilás vivem em blocos, ilustrações e fundos. Texto é sempre escuro (`ink`, `brand-tinta`, `brand-uva`) sobre fundo claro, ou claro sobre fundo escuro.
4. **Clareza antes de decoração.** Em informação de saúde, a leitura vem primeiro. Ilustração e cor ficam em volta, nunca por cima do dado.

## Cores

A paleta tem duas camadas. As **cores de marca** (`brand-*`) vêm do logo e são iguais nos dois temas; servem para logo, capas, ilustrações e marketing. Os **tokens de interface** (`surface-*`, `ink`, `primary`, `accent`…) são os que o app usa e mudam entre o tema claro e o escuro.

Cores de marca:
- **Pastéis:** `brand-rosa`, `brand-ceu`, `brand-lilas`. As três cores das letras. Sempre usadas juntas e em proporção parecida; nenhuma domina.
- **Uva:** `brand-uva`. A cor da assinatura. É o "texto da marca" em peças de marketing.
- **Pink:** `brand-pink`. A coleira. Um detalhe por peça, no máximo.
- **Branco e tinta:** `brand-branco` é o fundo do logo; `brand-tinta` é o roxo escuro adicionado ao sistema para texto sobre pastéis e para fundos escuros.

**Proporção numa peça de marca:** cerca de 60% de branco e neutros claros (`brand-branco`, `surface-100`, `surface-200`), 30% de pastéis divididos entre rosa, céu e lilás, 10% de `brand-uva`, `brand-tinta` e `brand-pink`.

**No app:**
- Fundo de tela em `surface-100`; cards e campos em `surface-raised`; faixas de separação em `surface-200`.
- Texto principal em `ink`; texto de apoio em `ink-muted`.
- Ação principal em `primary` (um uva um pouco mais escuro que o do logo, para aguentar texto pequeno) com texto `on-primary`.
- `accent` (pink) é reservado para compra, recompra e novidade. Se tudo for pink, nada se destaca.
- Estados: `success` (verde), `warning` (âmbar), `danger` (laranja-tijolo), `info` (azul). Verde e laranja não estão no logo e foram adicionados só para estado. Sempre acompanhados de ícone e palavra.
- `danger` foi puxado para o laranja de propósito, para não ser confundido com o pink de `accent`.

**Combinações proibidas:**
- Qualquer pastel como cor de texto sobre branco (1,6:1 a 2,1:1, ilegível).
- Pastel sobre pastel (rosa sobre lilás, céu sobre lilás…): as cores se misturam.
- Branco sobre pastel. Sobre rosa, céu ou lilás, o texto é `brand-tinta`.
- `brand-pink` como texto pequeno sobre branco (3,5:1). Para texto, use `accent`.

## Tipografia

Duas famílias do Google Fonts, gratuitas e disponíveis em qualquer ferramenta (Figma, Canva, web, app):

- **Fredoka** (`--font-display`) para títulos. Pesos 600 e 700. Tem pontas totalmente arredondadas, como as letras do logo. Use nos estilos `display-xl`, `display-lg`, `title`, `subtitle` e `overline`.
- **Nunito Sans** (`--font-body`) para texto corrido e interface. Pesos 400, 600 e 700. Use em `body-lg`, `body`, `body-strong` e `caption`.

Regras:
- Um `display-xl` por tela, no máximo. Títulos em frase normal ("Próximas vacinas"), nunca em caixa alta.
- `overline` é o único estilo em caixa alta, com espaçamento de 0,1em, como a assinatura "CUIDADO PARA PETS". Até 4 palavras. Em peças de marca, use `brand-uva`.
- Texto de orientação de cuidado em `body-lg`, com linhas de até ~65 caracteres.
- Números de saúde (peso, dose, datas) sempre no formato brasileiro: 18,4 kg · 07/11/2026 · 2 comprimidos ao dia.
- Não pinte palavras de títulos alternando rosa, céu e lilás para imitar o logo. Isso é exclusivo do logo.

## Espaço e forma

- Grade de 4px. Use os tokens `space-1` a `space-12`; a margem lateral das telas do app é `space-4` (16px).
- Cantos bem redondos, como as letras do logo: `radius-sm` em campos, `radius-md` em botões, `radius-lg` em cards e no ícone do app, `radius-pill` em tags e avatares.
- Uma única sombra, `shadow-card`. A hierarquia vem de cor de fundo e espaço, não de camadas de sombra.
- Alvos de toque com no mínimo 48px de altura.

## Foco e acessibilidade

- O anel de foco é `focus` (uva), 2px sólidos, afastado 2px do controle. Passa 3:1 em todas as superfícies, nos dois temas.
- Todo par de texto e fundo deste manual tem contraste de pelo menos 4,5:1 nos dois temas, exceto onde a nota do token diz o contrário.
- Estado nunca é comunicado só por cor: sempre ícone e palavra.

## Iconografia

- Ícones de traço (outline), 2px de espessura, pontas e cantos arredondados, em grade de 20px (16px dentro de tags). Combinam com o traço fino do novelo e dos bigodes do gato no logo.
- Biblioteca sugerida: **Lucide** (gratuita, mesmo estilo de traço). Ainda não há ícones próprios da marca. Quando o time desenhar ícones de pet (ração, vacina, pata, novelo, bolinha), siga as mesmas regras de traço.
- Ícones herdam a cor do texto ao lado (`currentColor`). Não use emoji como ícone na interface.

## Imagens e ilustração

- Fotos reais de pets com seus tutores, luz natural, ambientes de casa. Evite banco de imagens com estúdio branco e pets posando.
- Mostre cães **e** gatos, como o logo.
- Ilustrações no mesmo estilo do logo: formas chapadas em rosa, céu e lilás, rostinhos simples em `brand-uva` (olhos de ponto, sorriso de traço), detalhes em `brand-pink`, sem contorno e sem gradiente. Pets sempre brincando ou relaxados, nunca doentes ou tristes.
- Objetos de brincadeira (novelo, bolinha) são bons elementos gráficos soltos para peças de marketing.
- Nunca sobreponha texto a uma foto sem uma faixa sólida de `surface-100` ou `brand-tinta` atrás.

## Componentes

Os componentes iniciais (Button, Input, Tag, PetCard, Reminder) estão documentados em [05-componentes.md](05-componentes.md). Usam as classes de [tokens/componentes.css](tokens/componentes.css) (prefixo `ac-`) e leem todos os valores dos tokens; nunca escreva um hex direto no CSS.
