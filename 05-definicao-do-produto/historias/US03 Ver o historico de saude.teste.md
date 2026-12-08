# Testes · US03 Ver o histórico de saúde em um só lugar

História: [US03 Ver o historico de saude.md](US03%20Ver%20o%20historico%20de%20saude.md) · Grill-me: [US03 Ver o historico de saude.grillme.md](US03%20Ver%20o%20historico%20de%20saude.grillme.md)

Abordagem TDD: os testes verificam comportamento visível ao tutor nos *seams* abaixo.

## Seams

| Seam | O que observa |
|---|---|
| **LISTA** | Lista, agrupamento, filtros, anos anteriores, agendados, vazio |
| **RESUMO** | Resumo de saúde |
| **FORM** | Criar e editar consulta, exame e remédio; validações |
| **ANEXO** | Anexos de exame |
| **LEMB** | Lembretes gerados por registros |
| **RASC** | Rascunho de registro |
| **CLINICA** | Registros de clínica parceira (MVP) |

## Matriz de rastreabilidade

| Regra / Cenário | Casos |
|---|---|
| RN01 · Cenário 1 | LISTA-01, LISTA-02, LISTA-03 |
| RN02 | LISTA-04 |
| RN03 · Cenário 5 | RESUMO-01, RESUMO-02 |
| RN04 | FORM-01, FORM-02 |
| RN05 · Cenário 3 | FORM-03 |
| RN06 | FORM-04, FORM-05 |
| RN07 · Cenário 2 | LEMB-01 |
| RN08 | LEMB-02, LEMB-03 |
| RN09 · Cenário 4 | ANEXO-01, ANEXO-02, ANEXO-03, ANEXO-04 |
| RN10 | FORM-06 |
| RN11 | RASC-01 |
| RN12 | FORM-07 |
| RN13 · Cenário 6 | CLINICA-01, CLINICA-02 |
| RN14 | LISTA-06 |
| Vazio | LISTA-05 |

## Casos de teste

### LISTA

**LISTA-01** 🔴 Alta
Dado registros em outubro e novembro, quando o tutor abre o Prontuário, então vê "Novembro" antes de "Outubro", com os registros de cada mês do mais recente para o mais antigo.
Ref: RN01, Cenário 1

**LISTA-02** 🟡 Média
Dado registros de 2 anos atrás, quando o tutor abre o Prontuário, então eles não aparecem até tocar em "Ver anos anteriores".
Ref: RN01

**LISTA-03** 🟡 Média
Dado o filtro "Exames", então só aparecem exames, em linha do tempo por ano, com "Exame anterior: [data]".
Ref: RN01

**LISTA-04** 🟢 Baixa
Dado uma consulta agendada para a semana que vem, quando o tutor abre o Prontuário, então ela aparece no bloco "Agendado", antes da lista.
Ref: RN02

**LISTA-05** 🟡 Média
Dado um pet sem registros, quando o tutor abre o Prontuário, então vê "Nenhum registro no prontuário do [nome] ainda."; no filtro Consultas, vê a mensagem de vazio de consulta.
Ref: Seção 5

**LISTA-06** 🟢 Baixa
Dado um pet somente leitura (MVP), quando o tutor abre o Prontuário, então não vê "Registrar" nem "Editar".
Ref: RN14

### RESUMO

**RESUMO-01** 🔴 Alta
Dado uma consulta registrada hoje, quando o tutor volta ao Prontuário, então "Última consulta" mostra a data de hoje.
Ref: RN03, Cenário 2

**RESUMO-02** 🔴 Alta
Dado um remédio com fim ontem, quando o tutor abre o Prontuário, então ele não aparece em "Remédios em uso", mas continua na lista.
Ref: RN03, Cenário 5

### FORM

**FORM-01** 🔴 Alta
Dado o formulário de Consulta sem motivo, quando o tutor toca em "Salvar", então vê "Falta preencher o motivo." e nada é gravado.
Ref: RN04

**FORM-02** 🔴 Alta
Dado o formulário de Remédio com nome, dose, frequência e início válidos e sem fim, quando o tutor salva, então o remédio aparece na lista e em "Remédios em uso".
Ref: RN04, RN03

**FORM-03** 🔴 Alta
Dado o formulário de Exame com data de amanhã, quando o tutor salva, então vê a mensagem de data futura com a indicação de "Agendar".
Ref: RN05, Cenário 3

**FORM-04** 🟡 Média
Dado uma consulta em 10/11 com retorno em 01/11, quando o tutor salva, então vê "Confira o retorno: ele não pode ser antes da data da consulta."
Ref: RN06

**FORM-05** 🟡 Média
Dado um remédio com início em 10/11 e fim em 05/11, quando o tutor salva, então vê "Confira o fim: ele não pode ser antes do início."
Ref: RN06

**FORM-06** 🔴 Alta
Dado um exame com resultado preenchido, quando o tutor abre o detalhe, então vê "Converse com o veterinário do [nome] sobre este resultado." e nenhum texto do app interpreta o resultado.
Ref: RN10

**FORM-07** 🟡 Média
Dado o remédio criado no cadastro (US01), quando o tutor toca em "Editar", muda a frequência e salva, então o detalhe mostra a nova frequência.
Ref: RN12

### ANEXO

**ANEXO-01** 🔴 Alta
Dado o protótipo, quando o tutor anexa um PDF de 3 MB, então vê "Este arquivo tem mais de 1 MB…" e o arquivo não é anexado.
Ref: RN09, Cenário 4

**ANEXO-02** 🟡 Média
Dado 3 arquivos anexados no protótipo, quando o tutor tenta anexar o 4º, então vê "Você já anexou 3 arquivos. Remova um para anexar outro."
Ref: RN09

**ANEXO-03** 🟡 Média
Dado o formulário de Exame, quando o tutor anexa um .docx, então vê "Use PDF, PNG ou JPG."
Ref: RN09

**ANEXO-04** 🟡 Média
Dado o MVP, quando o tutor anexa um PDF de 8 MB, então o arquivo é anexado; com 11 MB, vê o aviso de arquivo grande.
Ref: RN09

### LEMB

**LEMB-01** 🔴 Alta
Dado uma consulta salva com retorno em 30 dias, então a central de lembretes mostra o retorno na data certa.
Ref: RN07, Cenário 2

**LEMB-02** 🟡 Média
Dado um remédio com fim em 5 dias, então a central de lembretes mostra "Fim do tratamento do [nome]: [remédio]" na data de fim.
Ref: RN08

**LEMB-03** 🟢 Baixa
Dado o MVP e um remédio a cada 12h com lembrete de dose ativado, então o tutor recebe um push a cada dose; ao desligar, os pushes param.
Ref: RN08

### RASC

**RASC-01** 🟡 Média
Dado o tutor no meio de um formulário de Exame, quando muda de aba e volta ao Prontuário, então vê "Você tem um registro não salvo. Continuar?"; "Continuar" reabre com os dados e "Descartar" apaga o rascunho.
Ref: RN11

### CLINICA (MVP)

**CLINICA-01** 🔴 Alta
Dado uma consulta enviada pela Clínica Bem-Estar, quando o tutor abre o detalhe, então vê o selo "Enviado pela Clínica Bem-Estar", pode acrescentar uma observação e não vê "Editar" nem "Excluir".
Ref: RN13, Cenário 6

**CLINICA-02** 🟢 Baixa
Dado a mesma consulta, quando o tutor toca em "Ocultar", então ela sai da lista principal e aparece no filtro "Mostrar ocultos"; ao tocar em "Reexibir", volta à lista.
Ref: RN13
