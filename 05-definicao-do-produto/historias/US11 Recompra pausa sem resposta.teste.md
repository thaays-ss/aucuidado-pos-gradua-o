# Testes · US11 Recompra pausa sem resposta

História: [US11 Recompra pausa sem resposta.md](US11%20Recompra%20pausa%20sem%20resposta.md) · Grill-me: [US11 Recompra pausa sem resposta.grillme.md](US11%20Recompra%20pausa%20sem%20resposta.grillme.md)

## Seams

| Seam | O que observa |
|---|---|
| **CONTA** | Contador de pedidos sem resposta |
| **PAUSA** | Estado pausado e ações |
| **MVP** | Push e e-mail |

## Matriz de rastreabilidade

| Regra / Cenário | Casos |
|---|---|
| RN01 | CONTA-01, CONTA-02 |
| RN02 · Cenário 2 | CONTA-03 |
| RN03 · Cenário 1 | PAUSA-01 |
| RN04 | PAUSA-02 |
| RN05 · Cenário 3 | PAUSA-03 |
| RN06 | PAUSA-04 |
| RN07 | MVP-01 |
| RN08 | CONTA-04 |

## Casos de teste

**CONTA-01** 🔴 Alta
Dado um pedido feito sem nenhuma ação do tutor desde o anterior, então o contador passa a 1.
Ref: RN01, RN02

**CONTA-02** 🟡 Média
Dado que o tutor só viu o banner do aviso, quando o pedido é feito, então o contador aumenta.
Ref: RN01

**CONTA-03** 🔴 Alta
Dado o contador em 1, quando o tutor adia o aviso seguinte, então o contador volta a 0.
Ref: RN02, Cenário 2

**CONTA-04** 🟢 Baixa
Dado duas recompras, uma com contador 2 e outra com 0, então só a primeira pausa.
Ref: RN08

**PAUSA-01** 🔴 Alta
Dado o contador em 2, quando chega a data do próximo pedido, então nenhum pedido é feito, o status é "Pausada" e aparece "A recompra da ração do Thor está pausada. Quer continuar?"
Ref: RN03, Cenário 1

**PAUSA-02** 🟡 Média
Dado a recompra pausada e a ração acabando em 5 dias, então o lembrete de ração "Vencendo" aparece.
Ref: RN04

**PAUSA-03** 🔴 Alta
Dado a recompra pausada, quando o tutor toca em "Continuar recompra", então o status volta a "Ativa", a próxima data é calculada a partir de hoje e o contador é 0.
Ref: RN05, Cenário 3

**PAUSA-04** 🟡 Média
Dado a recompra pausada, quando o tutor toca em "Cancelar" e confirma, então ela fica "Desativada".
Ref: RN06

**MVP-01** 🟡 Média
Dado o MVP, quando a recompra pausa, então o tutor recebe push e e-mail "Pausamos a recompra da ração do Thor", com atalho para continuar.
Ref: RN07
