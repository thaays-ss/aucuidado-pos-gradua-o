# Testes · US08 Comparar o preço por kg entre lojas

História: [US08 Comparar o preco por kg.md](US08%20Comparar%20o%20preco%20por%20kg.md) · Grill-me: [US08 Comparar o preco por kg.grillme.md](US08%20Comparar%20o%20preco%20por%20kg.grillme.md)

## Seams

| Seam | O que observa |
|---|---|
| **CARD** | Dados de cada oferta |
| **ORDEM** | Ordenação |
| **SELO** | Selos e estoque |
| **MVP** | Integração com lojas |

## Matriz de rastreabilidade

| Regra / Cenário | Casos |
|---|---|
| RN01 | CARD-01 |
| RN02 · Cenário 1, 4 | ORDEM-01, ORDEM-02, ORDEM-03 |
| RN03 · Cenário 3 | SELO-03, SELO-04 |
| RN04 · Cenário 2 | SELO-01, SELO-02 |
| RN05 | SELO-05 |
| RN06 | CARD-02 |
| RN07 | CARD-03 |
| RN08 | MVP-01, MVP-02 |

## Casos de teste

**CARD-01** 🔴 Alta
Dado uma ração de 10,1 kg a R$ 189,90, então o card mostra "R$ 189,90" e "R$ 18,80/kg".
Ref: RN01

**CARD-02** 🟢 Baixa
Dado a Agropecuária Boa Vista e um pacote de R$ 140,00, então o frete aparece como "Grátis".
Ref: RN06

**CARD-03** 🟢 Baixa
Dado o protótipo, então as lojas e multiplicadores seguem a tabela da RN07.
Ref: RN07

**ORDEM-01** 🔴 Alta
Dado a preferência "Economia", então a primeira oferta é a de menor preço por kg.
Ref: RN02, Cenário 1

**ORDEM-02** 🟡 Média
Dado a preferência "Qualidade", então a primeira oferta é a de maior avaliação.
Ref: RN02

**ORDEM-03** 🟡 Média
Dado a ordem por economia, quando o tutor escolhe "Mais bem avaliadas", então a Lojinha do Bairro passa a ser a primeira.
Ref: RN02, Cenário 4

**SELO-01** 🔴 Alta
Dado consumo de 300 g/dia e diferença de R$ 2,00/kg, então a oferta mais barata mostra "Economiza R$ 18,00 por mês".
Ref: RN04, Cenário 2

**SELO-02** 🟡 Média
Dado uma economia calculada de R$ 0,80, então o selo não aparece.
Ref: RN04

**SELO-03** 🔴 Alta
Dado uma loja sem estoque, então ela aparece no fim, com "Sem estoque agora", e "Escolher" fica indisponível.
Ref: RN03, Cenário 3

**SELO-04** 🟡 Média
Dado as 3 lojas sem estoque, então aparece "Nenhuma loja tem esta ração agora…" com "Ver parecidas".
Ref: RN03

**SELO-05** 🟢 Baixa
Dado as 3 lojas, então só a de maior avaliação tem "Mais bem avaliada".
Ref: RN05

**MVP-01** 🟡 Média
Dado o MVP e uma loja que não responde, então a oferta não aparece e o aviso "Algumas lojas não responderam…" é exibido.
Ref: RN08

**MVP-02** 🟢 Baixa
Dado o MVP e nenhuma loja respondendo, então aparece "Não conseguimos carregar as ofertas agora…".
Ref: RN08
