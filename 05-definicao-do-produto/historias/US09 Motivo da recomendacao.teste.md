# Testes · US09 Saber por que um produto foi recomendado

História: [US09 Motivo da recomendacao.md](US09%20Motivo%20da%20recomendacao.md) · Grill-me: [US09 Motivo da recomendacao.grillme.md](US09%20Motivo%20da%20recomendacao.grillme.md)

## Seams

| Seam | O que observa |
|---|---|
| **FILTRO** | Compatibilidade de produtos |
| **MOTIVO** | Texto do motivo e rodapé |
| **DISPENSA** | "Não serve para" |
| **RECALC** | Recalcular ao editar perfil |

## Matriz de rastreabilidade

| Regra / Cenário | Casos |
|---|---|
| RN01 | FILTRO-01, FILTRO-02 |
| RN02 · Cenário 1 | MOTIVO-01 |
| RN03 · Cenário 2 | FILTRO-03, FILTRO-04 |
| RN04 · Cenário 4 | MOTIVO-02 |
| RN05 | MOTIVO-03 |
| RN06 · Cenário 4 | MOTIVO-04 |
| RN07 · Cenário 3 | DISPENSA-01, DISPENSA-02 |
| RN08 | RECALC-01 |
| RN09 | FILTRO-05 |

## Casos de teste

**FILTRO-01** 🔴 Alta
Dado um gato, então nenhum produto exclusivo para cães aparece.
Ref: RN01

**FILTRO-02** 🟡 Média
Dado um cão filhote de porte pequeno, então não aparece ração para cão adulto de porte grande.
Ref: RN01

**FILTRO-03** 🔴 Alta
Dado "Alergia alimentar", então não há petiscos nem alimentação natural, e só rações que tratam alergia.
Ref: RN03, Cenário 2

**FILTRO-04** 🟡 Média
Dado um pet sem "Sobrepeso", então ração light não aparece.
Ref: RN03

**FILTRO-05** 🟢 Baixa
Dado um peixe no protótipo, então aparece "Ainda não temos produtos para o [nome] nesta demo."
Ref: RN09

**MOTIVO-01** 🔴 Alta
Dado o Thor (idoso, grande), então cada produto tem "Por que para o Thor:" com uma frase que cita idade, porte ou condição.
Ref: RN02, Cenário 1

**MOTIVO-02** 🔴 Alta
Dado qualquer perfil, então nenhum texto afirma doença nem recomenda cirurgia ou procedimento.
Ref: RN04, Cenário 4

**MOTIVO-03** 🟡 Média
Dado vacinas "Não sei" e "Sobrepeso", então a primeira orientação é sobre vacinas e a segunda, sobre sobrepeso.
Ref: RN05

**MOTIVO-04** 🟡 Média
Dado a lista de orientações, então o rodapé "Conteúdo ilustrativo. Converse com o veterinário do [nome]." aparece.
Ref: RN06

**DISPENSA-01** 🔴 Alta
Dado um produto compatível com Thor e Mel, quando o tutor toca em "Não serve para o Thor", então ele some só das recomendações do Thor.
Ref: RN07, Cenário 3

**DISPENSA-02** 🟡 Média
Dado um produto dispensado, quando o tutor abre "Produtos dispensados" e toca em "Trazer de volta", então ele volta às recomendações.
Ref: RN07

**RECALC-01** 🔴 Alta
Dado a Mel sem condições, quando o tutor marca "Sobrepeso" no perfil, então a ração light aparece e a orientação sobre sobrepeso entra na lista.
Ref: RN08
