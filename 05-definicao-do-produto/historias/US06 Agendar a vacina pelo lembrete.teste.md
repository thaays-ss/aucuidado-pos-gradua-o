# Testes · US06 Agendar a vacina atrasada pelo lembrete

História: [US06 Agendar a vacina pelo lembrete.md](US06%20Agendar%20a%20vacina%20pelo%20lembrete.md) · Grill-me: [US06 Agendar a vacina pelo lembrete.grillme.md](US06%20Agendar%20a%20vacina%20pelo%20lembrete.grillme.md)

## Seams

| Seam | O que observa |
|---|---|
| **FLUXO** | Etapas, confirmação, lembrete |
| **AGENDA** | Datas, horários, preços |
| **GESTAO** | Reagendar, cancelar, duplicado, pós-data |
| **MVP** | Confirmação da clínica e push |

## Matriz de rastreabilidade

| Regra / Cenário | Casos |
|---|---|
| RN01 · Cenário 1 | FLUXO-01 |
| RN02 | FLUXO-02 |
| RN03 · Cenário 2 | AGENDA-01, AGENDA-02, AGENDA-03 |
| RN04 | AGENDA-04 |
| RN05 · Cenário 1 | FLUXO-03 |
| RN06 · Cenário 4 | GESTAO-01 |
| RN07 · Cenário 3 | GESTAO-02, GESTAO-03 |
| RN08 | GESTAO-04 |
| RN09 | FLUXO-04 |
| RN10 | MVP-01, MVP-02 |
| RN11 | MVP-03 |

## Casos de teste

**FLUXO-01** 🔴 Alta
Dado o lembrete "V10 · Atrasada" da Mel, quando a tutora toca em "Agendar", então abre a etapa 1 com o motivo "V10" e a Mel já escolhidos.
Ref: RN01, Cenário 1

**FLUXO-02** 🟡 Média
Dado um gato e o motivo "Banho", então só aparecem locais que oferecem banho para gatos.
Ref: RN02

**FLUXO-03** 🔴 Alta
Dado as 3 etapas preenchidas, quando a tutora confirma, então vê a mensagem "Agendado: …", o lembrete passa a "Agendada para DD/MM" e o agendamento aparece no bloco "Agendado".
Ref: RN05, Cenário 1

**FLUXO-04** 🟢 Baixa
Dado o protótipo em modo teste, quando a tutora escolhe "Passeio e cuidadores", então o fluxo funciona com selo "Plus".
Ref: RN09

**AGENDA-01** 🔴 Alta
Dado a etapa 2, então só aparecem os próximos 14 dias, domingo sem horários, e horários das 8h às 18h de 30 em 30 min.
Ref: RN03

**AGENDA-02** 🟡 Média
Dado um dia sem horário livre, quando a tutora toca nele, então vê "Sem horários neste dia. O próximo livre é …".
Ref: RN03, Cenário 2

**AGENDA-03** 🟢 Baixa
Dado um local sem horário nos próximos 15 dias, então vê "Este local não tem horários nos próximos 15 dias. Escolha outro local."
Ref: RN03

**AGENDA-04** 🟡 Média
Dado banho para um cão grande no local com fator 1,2, então o valor exibido é R$ 60 × 1,2 × 1,6 = R$ 115,20.
Ref: RN04

**GESTAO-01** 🔴 Alta
Dado a V10 da Mel agendada, quando a tutora tenta agendar a V10 de novo, então vê o aviso com "Ver agendamento" e "Reagendar".
Ref: RN06, Cenário 4

**GESTAO-02** 🔴 Alta
Dado a V10 agendada, quando a tutora cancela e confirma, então o status é "Cancelado" e o lembrete volta a atrasado.
Ref: RN07, Cenário 3

**GESTAO-03** 🟡 Média
Dado a V10 agendada, quando a tutora toca em "Reagendar" e escolhe outro horário, então o agendamento muda de data e o lembrete mostra a nova data.
Ref: RN07

**GESTAO-04** 🟡 Média
Dado um agendamento cuja data passou sem registro, quando a tutora abre o Prontuário, então vê "Aconteceu? Registre a V10", que abre o registro da US04.
Ref: RN08

**MVP-01** 🟡 Média
Dado o MVP, quando a tutora confirma, então o status é "Aguardando confirmação" até a clínica confirmar.
Ref: RN10

**MVP-02** 🟡 Média
Dado o MVP e um horário ocupado por outra pessoa durante a revisão, quando a tutora confirma, então vê "Esse horário acabou de ser ocupado. Escolha outro." e volta à etapa 2.
Ref: RN10

**MVP-03** 🟢 Baixa
Dado o MVP com push ativado, na véspera do agendamento a tutora recebe o lembrete.
Ref: RN11
