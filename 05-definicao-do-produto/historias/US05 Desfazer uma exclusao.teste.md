# Testes · US05 Desfazer uma exclusão

História: [US05 Desfazer uma exclusao.md](US05%20Desfazer%20uma%20exclusao.md) · Grill-me: [US05 Desfazer uma exclusao.grillme.md](US05%20Desfazer%20uma%20exclusao.grillme.md)

## Seams

| Seam | O que observa |
|---|---|
| **EXCLUIR** | Excluir e toast |
| **DESFAZER** | Restauração |
| **BORDA** | Navegação, exclusões seguidas, restrições |

## Matriz de rastreabilidade

| Regra / Cenário | Casos |
|---|---|
| RN01 | EXCLUIR-01 |
| RN02 · Cenário 1, 2 | DESFAZER-01, EXCLUIR-02 |
| RN03 | DESFAZER-02 |
| RN04 | BORDA-01 |
| RN05 · Cenário 3 | BORDA-02 |
| RN06 | BORDA-03 |
| RN07 · Cenário 4 | BORDA-04 |
| RN08 | BORDA-05 |
| RN09 | BORDA-06 |

## Casos de teste

**EXCLUIR-01** 🔴 Alta
Dado o detalhe de uma consulta, quando o tutor toca em "Excluir", então volta ao Prontuário sem confirmação, a consulta some e o toast "Consulta de rotina excluída." aparece com "Desfazer".
Ref: RN01

**EXCLUIR-02** 🔴 Alta
Dado o toast visível, quando passam 5 s sem ação, então o toast some e a consulta não volta mais.
Ref: RN02, Cenário 2

**DESFAZER-01** 🔴 Alta
Dado uma vacina excluída com anexo, quando o tutor toca em "Desfazer" em até 5 s, então a vacina volta na mesma posição, com o mesmo anexo e os mesmos dados.
Ref: RN02, Cenário 1

**DESFAZER-02** 🔴 Alta
Dado a única V10 do Thor, quando o tutor a exclui, então o lembrete da V10 muda de "Em dia" para atrasado; ao desfazer, volta a "Em dia".
Ref: RN03

**BORDA-01** 🟡 Média
Dado um registro do Thor excluído, quando o tutor troca para a Mel e toca em "Desfazer" em até 5 s, então o registro volta ao Prontuário do Thor.
Ref: RN04

**BORDA-02** 🟡 Média
Dado um exame excluído e, em seguida, uma consulta excluída, quando o tutor toca em "Desfazer", então só a consulta volta.
Ref: RN05, Cenário 3

**BORDA-03** 🟢 Baixa
Dado uma vacina que encerrou um agendamento, quando o tutor a exclui e desfaz, então o agendamento continua "Realizado" nos dois momentos.
Ref: RN06

**BORDA-04** 🟡 Média
Dado um registro enviado pela clínica (MVP) ou um pet somente leitura, então o detalhe não mostra "Excluir".
Ref: RN07, Cenário 4

**BORDA-05** 🟢 Baixa
Dado a exclusão de um pet (US02), então aparece confirmação e não há toast com "Desfazer".
Ref: RN08

**BORDA-06** 🟢 Baixa
Dado o MVP, quando o tutor exclui um registro e fecha o app em 2 s, então ao reabrir o registro não existe mais.
Ref: RN09
