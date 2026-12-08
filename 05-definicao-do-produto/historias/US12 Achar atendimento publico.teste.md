# Testes · US12 Achar atendimento público

História: [US12 Achar atendimento publico.md](US12%20Achar%20atendimento%20publico.md) · Grill-me: [US12 Achar atendimento publico.grillme.md](US12%20Achar%20atendimento%20publico.grillme.md)

## Seams

| Seam | O que observa |
|---|---|
| **DESTAQUE** | Destaque pelo perfil |
| **LISTA** | Cards, filtros, validade |
| **REGIAO** | Região do tutor (MVP) |

## Matriz de rastreabilidade

| Regra / Cenário | Casos |
|---|---|
| RN01 · Cenário 1 | DESTAQUE-01, DESTAQUE-02, DESTAQUE-03 |
| RN02 · Cenário 2 | LISTA-01, LISTA-02 |
| RN03 | LISTA-03 |
| RN04 · Cenário 3 | REGIAO-01, REGIAO-02 |
| RN05 | REGIAO-03 |
| RN06 | LISTA-04 |
| RN07 | LISTA-05 |

## Casos de teste

**DESTAQUE-01** 🔴 Alta
Dado o Thor adulto não castrado, então o destaque é castração.
Ref: RN01, Cenário 1

**DESTAQUE-02** 🟡 Média
Dado a Mel castrada com vacinas "Não sei", então o destaque é vacinação.
Ref: RN01

**DESTAQUE-03** 🟢 Baixa
Dado um pet castrado, vacinado e com microchip, então não há destaque.
Ref: RN01

**LISTA-01** 🔴 Alta
Dado a lista, então cada card mostra tipo, preço, endereço, horário, fonte e data de atualização.
Ref: RN02, Cenário 2

**LISTA-02** 🟡 Média
Dado o MVP e um serviço atualizado há 7 meses, então ele não aparece.
Ref: RN02

**LISTA-03** 🟢 Baixa
Dado um serviço gratuito, então o preço aparece como "Gratuito".
Ref: RN03

**LISTA-04** 🟡 Média
Dado o detalhe de um serviço, então há "Como chegar" e "Ligar" ou "Abrir site", e nenhum botão de agendar.
Ref: RN06

**LISTA-05** 🟢 Baixa
Dado o protótipo, então os serviços aparecem rotulados como exemplo.
Ref: RN07

**REGIAO-01** 🔴 Alta
Dado o MVP, tutor sem endereço e sem localização, então aparece "Informe seu CEP para ver os serviços perto de você."
Ref: RN04, Cenário 3

**REGIAO-02** 🟡 Média
Dado o MVP e CEP de uma cidade sem serviços cadastrados, então aparece "Ainda não temos serviços públicos cadastrados na sua região…".
Ref: RN04

**REGIAO-03** 🟢 Baixa
Dado o detalhe de um serviço, quando o tutor toca em "Informar problema", então vê "Obrigado. Vamos conferir esta informação."
Ref: RN05
