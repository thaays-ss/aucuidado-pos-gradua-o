# Testes · US02 Alternar entre vários pets

História: [US02 Alternar entre varios pets.md](US02%20Alternar%20entre%20varios%20pets.md) · Grill-me: [US02 Alternar entre varios pets.grillme.md](US02%20Alternar%20entre%20varios%20pets.grillme.md)

Abordagem TDD: os testes verificam comportamento visível ao tutor nos *seams* abaixo.

## Seams

| Seam | O que observa |
|---|---|
| **SELETOR** | Folha "Seus pets": lista, ordem, contador, troca |
| **SINO** | Contador somado e troca pelo lembrete |
| **LIMITE** | Bloqueio do 11º pet |
| **ARQUIVO** | Arquivar, motivo, reativar |
| **EXCLUSAO** | Excluir pet |
| **PLANO** | Regras do Plus e downgrade (MVP) |

## Matriz de rastreabilidade

| Regra / Cenário | Casos |
|---|---|
| RN01 | SELETOR-01, SELETOR-02 |
| RN02 · Cenário 1 | SELETOR-03 |
| RN03 | SELETOR-04, SELETOR-05 |
| RN04 · Cenário 2 | SINO-01, SINO-02 |
| RN05 · Cenário 3 | LIMITE-01, LIMITE-02 |
| RN06 | SELETOR-06 |
| RN07 · Cenário 4 | ARQUIVO-01, ARQUIVO-02, ARQUIVO-07 |
| RN08 · Cenário 4 | ARQUIVO-03, ARQUIVO-04 |
| RN09 · Cenário 5 | ARQUIVO-05 |
| RN10 | EXCLUSAO-01, EXCLUSAO-02 |
| RN11 | PLANO-01 |
| RN12 · Cenário 6 | PLANO-02, PLANO-03 |
| RN13 | ARQUIVO-06 |

## Casos de teste

### SELETOR

**SELETOR-01** 🔴 Alta
Dado Thor (1º) e Mel (2º) ativos, quando o tutor abre o seletor, então vê Thor e depois Mel, com foto ou inicial, nome e espécie.
Ref: RN01

**SELETOR-02** 🟡 Média
Dado que a Mel tem 2 lembretes atrasados e 1 vencendo, quando o tutor abre o seletor, então a Mel mostra o contador 3.
Ref: RN01

**SELETOR-03** 🔴 Alta
Dado o tutor na aba Prontuário do Thor, quando troca para a Mel, então continua na aba Prontuário e todos os registros exibidos são da Mel.
Ref: RN02, Cenário 1

**SELETOR-04** 🟡 Média
Dado que o último pet usado foi a Mel, quando o tutor fecha e abre o app, então a Mel está selecionada.
Ref: RN03

**SELETOR-05** 🟢 Baixa
Dado que o último pet usado foi arquivado, quando o tutor abre o app, então o primeiro pet ativo está selecionado.
Ref: RN03

**SELETOR-06** 🟡 Média
Dado o tutor registrando uma vacina do Thor, quando troca para a Mel e volta ao Thor, então vê "Você tem um registro não salvo. Continuar?" com os dados preenchidos.
Ref: RN06

### SINO

**SINO-01** 🔴 Alta
Dado Thor com 1 lembrete atrasado e Mel com 2 vencendo, quando o tutor olha o sino, então o contador mostra 3.
Ref: RN04

**SINO-02** 🔴 Alta
Dado o Thor selecionado, quando o tutor toca no lembrete da Mel na central de lembretes, então a Mel passa a ser o pet selecionado e a ação do lembrete abre.
Ref: RN04, Cenário 2

### LIMITE

**LIMITE-01** 🔴 Alta
Dado 8 pets ativos e 2 arquivados, quando o tutor toca em "Adicionar outro pet", então vê o aviso de limite e o cadastro não abre.
Ref: RN05, Cenário 3

**LIMITE-02** 🟡 Média
Dado 9 pets (ativos e arquivados), quando o tutor toca em "Adicionar outro pet", então o cadastro abre normalmente.
Ref: RN05

### ARQUIVO

**ARQUIVO-01** 🔴 Alta
Dado o Thor com recompra ativa, quando o tutor arquiva o Thor, então vê o aviso de recompra cancelada e, ao confirmar, o Thor sai do seletor e do contador do sino, e a recompra fica cancelada.
Ref: RN07, Cenário 4

**ARQUIVO-07** 🟡 Média
Dado o Thor com uma consulta agendada para a semana que vem, quando o tutor arquiva o Thor, então o aviso cita os agendamentos e, ao confirmar, a consulta fica cancelada.
Ref: RN07

**ARQUIVO-02** 🟡 Média
Dado o Thor arquivado, quando o tutor abre "Pets arquivados", então vê o Thor com o histórico disponível para consulta.
Ref: RN07

**ARQUIVO-03** 🔴 Alta
Dado o arquivamento do Thor, quando o tutor escolhe "Faleceu" e confirma, então vê "Sentimos muito pelo Thor." e nenhum lembrete, oferta ou notificação sobre o Thor aparece depois.
Ref: RN08, Cenário 4

**ARQUIVO-04** 🟢 Baixa
Dado o arquivamento, quando o tutor não escolhe motivo e confirma, então o pet é arquivado normalmente.
Ref: RN08

**ARQUIVO-05** 🟡 Média
Dado a Mel arquivada com vacina vencida no histórico, quando o tutor toca em "Reativar", então a Mel volta ao seletor e o lembrete da vacina aparece como atrasado.
Ref: RN09, Cenário 5

**ARQUIVO-06** 🟡 Média
Dado que o Thor é o único pet ativo, quando o tutor toca em "Arquivar", então vê o aviso de último pet e, ao confirmar, volta às Boas-vindas.
Ref: RN13

### EXCLUSAO

**EXCLUSAO-01** 🔴 Alta
Dado a Mel com registros, quando o tutor toca em "Excluir" e confirma, então a Mel e todo o histórico dela somem do app.
Ref: RN10

**EXCLUSAO-02** 🟡 Média
Dado a confirmação de exclusão, quando o tutor toca em "Voltar", então nada é apagado.
Ref: RN10

### PLANO (MVP)

**PLANO-01** 🟡 Média
Dado o protótipo em modo teste, quando o tutor toca em "Adicionar outro pet", então o cadastro abre e o botão mostra o selo "Plus".
Ref: RN11

**PLANO-02** 🔴 Alta
Dado um tutor Plus com Thor e Mel, quando o plano volta para Grátis, então o app pede para escolher 1 pet ativo e o outro fica com cadeado, sem dados apagados.
Ref: RN12, Cenário 6

**PLANO-03** 🟡 Média
Dado a Mel somente leitura, quando o tutor tenta registrar uma vacina, então vê "A Mel está só para consulta no plano Grátis…" com "Conhecer o Plus", e o registro não é criado.
Ref: RN12
