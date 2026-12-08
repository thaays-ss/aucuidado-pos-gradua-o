# Testes · US04 Registrar uma vacina em poucos toques

História: [US04 Registrar uma vacina.md](US04%20Registrar%20uma%20vacina.md) · Grill-me: [US04 Registrar uma vacina.grillme.md](US04%20Registrar%20uma%20vacina.grillme.md)

Abordagem TDD: os testes verificam comportamento visível ao tutor nos *seams* abaixo.

## Seams

| Seam | O que observa |
|---|---|
| **RAPIDO** | Caminho mínimo e confirmação |
| **DOSE** | Cálculo da próxima dose |
| **VALID** | Datas, campos e duplicidade |
| **AGENDA** | Encerrar agendamento |
| **FOTO** | Foto da carteirinha |

## Matriz de rastreabilidade

| Regra / Cenário | Casos |
|---|---|
| RN01 · Cenário 1 | RAPIDO-01 |
| RN02 | VALID-05, DOSE-04 |
| RN03 · Cenário 2 | DOSE-01, DOSE-02, DOSE-03 |
| RN04 · Cenário 3 | VALID-01, VALID-02 |
| RN05 · Cenário 4 | VALID-03, VALID-04 |
| RN06 · Cenário 5 | AGENDA-01, AGENDA-02 |
| RN07 · Cenário 1 | RAPIDO-01, RAPIDO-02 |
| RN08 · Cenário 6 | FOTO-01, FOTO-02 |
| RN09 · Cenário 7 | FOTO-03 |
| RN10 | FOTO-04 |
| RN11 | FOTO-05 |

## Casos de teste

### RAPIDO

**RAPIDO-01** 🔴 Alta
Dado o Início do Thor (cão adulto), quando o tutor toca em "Registrar vacina", escolhe "V10" e toca em "Salvar", então o registro é criado com a data de hoje em 3 toques, o app volta ao Início e mostra "V10 do Thor registrada. Próxima dose em [MM/AAAA]."
Ref: RN01, RN07, Cenário 1

**RAPIDO-02** 🟡 Média
Dado que o tutor veio do Prontuário, quando salva a vacina, então volta ao Prontuário e o lembrete da V10 aparece como "Em dia · próxima em MM/AAAA".
Ref: RN07

### DOSE

**DOSE-01** 🔴 Alta
Dado um cão adulto, quando registra a Antirrábica hoje, então a próxima dose sugerida é daqui a 1 ano.
Ref: RN03

**DOSE-02** 🔴 Alta
Dado um cão filhote sem V10, quando registra a 1ª V10 hoje, então a próxima dose sugerida é daqui a 21 dias.
Ref: RN03, Cenário 2

**DOSE-03** 🟡 Média
Dado um gato filhote com 2 doses de V4, quando registra a 3ª, então a próxima dose sugerida é daqui a 1 ano.
Ref: RN03, Cenário 2

**DOSE-04** 🟡 Média
Dado uma ave, quando registra "Outra vacina", então o campo próxima dose vem vazio e é preenchido pelo tutor.
Ref: RN02

### VALID

**VALID-01** 🔴 Alta
Dado o formulário, quando a data é amanhã e o tutor salva, então vê a mensagem de data futura com "use Agendar" e nada é gravado.
Ref: RN04, Cenário 3

**VALID-02** 🟡 Média
Dado aplicação hoje e próxima dose ontem, quando salva, então vê "Confira a próxima dose: ela não pode ser antes da data da aplicação."
Ref: RN04

**VALID-03** 🔴 Alta
Dado uma Antirrábica registrada hoje, quando o tutor registra outra Antirrábica hoje, então vê "Essa vacina já está registrada nesta data." e nada é gravado.
Ref: RN05, Cenário 4

**VALID-04** 🟡 Média
Dado uma Antirrábica de 1 ano atrás, quando o tutor registra a Antirrábica hoje, então o registro é salvo como nova dose e a próxima dose passa a ser daqui a 1 ano.
Ref: RN05

**VALID-05** 🟡 Média
Dado "Outra vacina" sem nome, quando salva, então vê "Falta escrever o nome da vacina."
Ref: RN02

### AGENDA

**AGENDA-01** 🔴 Alta
Dado uma V10 do Thor agendada, quando o tutor registra a V10 e toca em "Registrar e encerrar agendamento", então o registro é salvo e o agendamento fica "Realizado".
Ref: RN06, Cenário 5

**AGENDA-02** 🟢 Baixa
Dado o mesmo aviso, quando o tutor toca em "Só registrar", então o registro é salvo e o agendamento continua ativo.
Ref: RN06

### FOTO

**FOTO-01** 🔴 Alta
Dado um gato e uma foto legível, quando o tutor envia a foto, então vê a lista lida para conferir e nenhum registro existe antes de tocar em "Salvar vacinas".
Ref: RN08, Cenário 6

**FOTO-02** 🟡 Média
Dado a lista lida, quando o tutor corrige uma data, remove um item e toca em "Salvar vacinas", então só os itens conferidos são criados, com a foto anexada.
Ref: RN08

**FOTO-03** 🔴 Alta
Dado uma foto borrada, quando o tutor envia, então vê "Não conseguimos ler a carteirinha…" com "Tirar outra foto" e "Registrar à mão", e nada é salvo.
Ref: RN09, Cenário 7

**FOTO-04** 🟡 Média
Dado uma vacina lida com data futura, então ela aparece marcada com o erro de data e "Salvar vacinas" não a grava até ser corrigida ou removida.
Ref: RN10

**FOTO-05** 🟢 Baixa
Dado o protótipo em modo teste, quando o tutor abre "Foto da carteirinha", então o fluxo funciona e mostra o selo "Plus"; para uma ave, vê "A leitura da carteirinha funciona só para cães e gatos por enquanto."
Ref: RN11, RN08
