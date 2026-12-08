> Projeto G2 · Personalização do relacionamento entre pet shops e tutores · Produto: **AuCuidado**

# Logo em vetor (v1)

Vetorização automática do logo versão 1, feita em 07/11/2026 a partir de [../aucuidado-logo-v1.jpg](../aucuidado-logo-v1.jpg) (1536×768).

| Arquivo | Uso |
|---|---|
| [aucuidado-logo-v1.svg](aucuidado-logo-v1.svg) | Principal. Colorido com assinatura, fundo transparente. Para fundo branco ou `surface-100`. |
| [aucuidado-logo-v1-sem-assinatura.svg](aucuidado-logo-v1-sem-assinatura.svg) | Sem "CUIDADO PARA PETS". Para logos com menos de 240px de largura. Funciona em fundo claro e em `brand-tinta`. |
| [aucuidado-logo-v1-negativo.svg](aucuidado-logo-v1-negativo.svg) | Para fundo escuro (`brand-tinta` `#33254A`). A assinatura passa de uva para lilás. |
| [aucuidado-logo-v1-transparente.png](aucuidado-logo-v1-transparente.png) | PNG com fundo transparente, na resolução original. Para ferramentas que não aceitam SVG. |

![Logo vetorizado](aucuidado-logo-v1.svg)

## Como foi feito

1. O JPG foi ampliado 3 vezes e cada pixel foi trocado pela cor da marca mais próxima: rosa `#F49CB8`, céu `#8DD1F5`, lilás `#C4A8DC`, uva `#7B5DA8` e pink `#E4508C`. O branco virou transparente.
2. A imagem foi traçada em curvas com o [vtracer](https://github.com/visioncortex/vtracer).
3. Toda cor do SVG foi conferida e trocada pelo hex exato do token `brand-*`. Não sobrou nenhum tom intermediário.

## Limitações (ler antes de imprimir)

Os arquivos são uma **vetorização automática**, não um redesenho feito à mão. Servem para protótipos, apresentações, telas e redes sociais. Antes de imprimir em grande formato ou de registrar a marca, um designer deve refinar no Figma ou no Illustrator:

- As curvas acompanham o JPG, então pequenas irregularidades das bordas viraram curvas. Dá para notar em ampliações muito grandes.
- Os detalhes brancos (a costura da bolinha, a linha entre a perna e o corpo do gato e do cachorro, o miolo das letras) são **buracos transparentes**, não formas brancas. Sobre fundo escuro eles aparecem na cor do fundo. É o comportamento esperado de um logo, mas confira.
- A assinatura "CUIDADO PARA PETS" foi traçada como desenho, não é texto editável. Para mudar a assinatura, ela precisa ser redesenhada.
- Ainda faltam a versão monocromática, a versão simplificada para tamanhos pequenos e os símbolos (cachorro e gato separados). Ver pendências em [../../02-logotipo.md](../../02-logotipo.md).

O script que gerou os arquivos não está no projeto. Para refazer a partir de um PNG melhor, peça ao Claude: "vetorize o logo de novo a partir deste arquivo".
