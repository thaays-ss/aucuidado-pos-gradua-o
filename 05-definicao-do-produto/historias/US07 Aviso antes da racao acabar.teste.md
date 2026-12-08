# Testes · US07 Ser avisado antes de a ração acabar

História: [US07 Aviso antes da racao acabar.md](US07%20Aviso%20antes%20da%20racao%20acabar.md) · Grill-me: [US07 Aviso antes da racao acabar.grillme.md](US07%20Aviso%20antes%20da%20racao%20acabar.grillme.md)

## Seams

| Seam | O que observa |
|---|---|
| **CALC** | Cálculo de consumo e dias restantes |
| **ESTADO** | Estados e lembretes |
| **ACAO** | "Já comprei" e convite |

## Matriz de rastreabilidade

| Regra / Cenário | Casos |
|---|---|
| RN01 · Cenário 3 | ACAO-03 |
| RN02 | CALC-01, CALC-02, CALC-03 |
| RN03 · Cenário 1 | CALC-01 |
| RN04 | ESTADO-01, ESTADO-02, ESTADO-03 |
| RN05 | ESTADO-04 |
| RN06 · Cenário 2 | ACAO-01, ACAO-02 |
| RN07 | CALC-04 |
| RN08 · Cenário 4 | ESTADO-05 |
| RN09 | CALC-05 |
| RN10 | ESTADO-06 |

## Casos de teste

**CALC-01** 🔴 Alta
Dado um cão adulto de 20 kg, pacote de 10,1 kg comprado há 27 dias, sem gramas informados, então o consumo é 300 g/dia e faltam 6 dias.
Ref: RN02, RN03, Cenário 1

**CALC-02** 🟡 Média
Dado 250 g/dia informados pelo tutor, então o app usa 250 g, não o fator.
Ref: RN02

**CALC-03** 🟡 Média
Dado alimentação "Mista" para um cão adulto de 20 kg, então o consumo usado é 150 g/dia.
Ref: RN02

**CALC-04** 🟡 Média
Dado o Thor com 6 dias restantes, quando o tutor muda os gramas por dia de 300 para 200, então a previsão passa a 9 dias na hora.
Ref: RN07

**CALC-05** 🟢 Baixa
Dado uma ave sem gramas por dia, então não há previsão; ao informar 20 g/dia e pacote de 1 kg, a previsão aparece.
Ref: RN09

**ESTADO-01** 🔴 Alta
Dado 8 dias restantes, então o estado é "Em dia" e não há lembrete.
Ref: RN04

**ESTADO-02** 🔴 Alta
Dado 7 dias restantes, então o estado é "Vencendo" e aparece "A ração do Thor acaba em cerca de 7 dias."
Ref: RN04

**ESTADO-03** 🟡 Média
Dado o pacote esgotado há 3 dias, então aparece "A ração do Thor acabou há 3 dias."
Ref: RN04

**ESTADO-04** 🟡 Média
Dado a ração "Vencendo", quando o tutor abre o app duas vezes na mesma sessão, então o banner aparece só na primeira.
Ref: RN05

**ESTADO-05** 🟡 Média
Dado uma recompra ativa, então o bloco mostra a data do próximo pedido e não há lembrete de ração.
Ref: RN08, Cenário 4

**ESTADO-06** 🟢 Baixa
Dado o MVP com push, quando a ração entra em "Vencendo", então o tutor recebe um push.
Ref: RN10

**ACAO-01** 🔴 Alta
Dado a ração "Vencendo", quando o tutor toca em "Já comprei" e confirma hoje e 10,1 kg, então o estado volta a "Em dia".
Ref: RN06, Cenário 2

**ACAO-02** 🟡 Média
Dado "Já comprei" com data de amanhã, então aparece "Confira a data: a compra não pode ser no futuro."
Ref: RN06

**ACAO-03** 🟡 Média
Dado um pet sem dados de ração, então Compras mostra o convite "Informe a ração do [nome]…" e, ao tocar, abre o passo 7 do cadastro.
Ref: RN01, Cenário 3
