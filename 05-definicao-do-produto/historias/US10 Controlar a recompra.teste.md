# Testes · US10 Confirmar, adiar, alterar ou cancelar a recompra

História: [US10 Controlar a recompra.md](US10%20Controlar%20a%20recompra.md) · Grill-me: [US10 Controlar a recompra.grillme.md](US10%20Controlar%20a%20recompra.grillme.md)

## Seams

| Seam | O que observa |
|---|---|
| **CONFIG** | Configurar e ativar |
| **CALC** | Datas, duração, total |
| **AVISO** | Aviso e ações |
| **REGRA** | Unicidade, perfil, plano |

## Matriz de rastreabilidade

| Regra / Cenário | Casos |
|---|---|
| RN01 | CALC-01, CALC-02 |
| RN02 | CALC-03, CALC-04 |
| RN03 | CALC-05 |
| RN04 | AVISO-01 |
| RN05 · Cenário 2 | AVISO-02 |
| RN06 · Cenário 3 | AVISO-03 |
| RN07 | AVISO-04 |
| RN08 · Cenário 4 | AVISO-05, AVISO-06 |
| RN09 | REGRA-01 |
| RN10 | AVISO-07 |
| RN11 | REGRA-02 |
| RN12 | REGRA-03 |
| Cenário 1 | CONFIG-01 |

## Casos de teste

**CONFIG-01** 🔴 Alta
Dado a oferta escolhida, quando o tutor escolhe quantidade 2 e ativa, então a recompra fica "Ativa" com total e data do próximo pedido.
Ref: Cenário 1

**CALC-01** 🔴 Alta
Dado a ração acabando em 20 dias e loja com prazo de 3 dias, então a data do pedido é daqui a 15 dias.
Ref: RN01

**CALC-02** 🟡 Média
Dado a ração acabando em 3 dias e loja com prazo de 3 dias, então a data do pedido é hoje (nunca antes de hoje).
Ref: RN01

**CALC-03** 🟡 Média
Dado pacote de 10 kg, quantidade 2 e consumo de 300 g/dia, então a duração estimada é 66 dias.
Ref: RN02

**CALC-04** 🟢 Baixa
Dado recompra de antipulgas, então a duração é 90 dias.
Ref: RN02

**CALC-05** 🟡 Média
Dado preço R$ 89,90, quantidade 2 e frete R$ 9,90, então o total é R$ 189,70.
Ref: RN03

**AVISO-01** 🔴 Alta
Dado um pedido em 3 dias, então o aviso mostra produto, quantidade, loja, total, data e as 4 ações.
Ref: RN04

**AVISO-02** 🔴 Alta
Dado o aviso, quando o tutor abre e toca em "Confirmar recompra", então o pedido fica confirmado em 2 toques.
Ref: RN05, Cenário 2

**AVISO-03** 🟡 Média
Dado o aviso, quando o tutor adia 7 dias, então a data avança 7 dias e um novo aviso aparece 3 dias antes da nova data.
Ref: RN06, Cenário 3

**AVISO-04** 🟡 Média
Dado o aviso, quando o tutor toca em "Alterar" e troca a loja, então vê a nova data e o novo total antes de salvar.
Ref: RN07

**AVISO-05** 🔴 Alta
Dado o aviso, quando o tutor toca em "Cancelar", então vê a confirmação; ao confirmar, a recompra fica "Desativada".
Ref: RN08, Cenário 4

**AVISO-06** 🟡 Média
Dado uma recompra desativada, quando o tutor toca em "Ativar de novo", então volta à configuração com os dados anteriores.
Ref: RN08

**AVISO-07** 🟡 Média
Dado o aviso sem resposta, quando chega a data, então o pedido é feito (salvo a pausa da US11).
Ref: RN10

**REGRA-01** 🟡 Média
Dado uma recompra ativa da ração do Thor, quando o tutor tenta ativar outra da mesma ração, então vê "O Thor já tem recompra desta ração…".
Ref: RN09

**REGRA-02** 🟢 Baixa
Dado o protótipo em modo teste, então "Ativar recompra" funciona com selo "Plus".
Ref: RN11

**REGRA-03** 🟡 Média
Dado o Thor fazendo 7 anos, quando a ração de adulto deixa de ser compatível, então o próximo aviso mostra "Trocamos a ração da recompra do Thor…".
Ref: RN12
