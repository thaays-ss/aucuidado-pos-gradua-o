# Testes · US13 Conhecer o Plus antes de pagar

História: [US13 Conhecer o Plus.md](US13%20Conhecer%20o%20Plus.md) · Grill-me: [US13 Conhecer o Plus.grillme.md](US13%20Conhecer%20o%20Plus.grillme.md)

## Seams

| Seam | O que observa |
|---|---|
| **VITRINE** | Tela Planos |
| **SELO** | Selo e folha do Plus |
| **MVP** | Bloqueio real |

## Matriz de rastreabilidade

| Regra / Cenário | Casos |
|---|---|
| RN01 · Cenário 1 | SELO-01, SELO-02 |
| RN02 · Cenário 2 | VITRINE-01 |
| RN03 | VITRINE-02 |
| RN04 | VITRINE-03 |
| RN05 | SELO-03 |
| RN06 · Cenário 3 | MVP-01 |
| RN07 | VITRINE-04 |

## Casos de teste

**SELO-01** 🔴 Alta
Dado o modo teste, quando o tutor usa recompra, segundo pet ou foto da carteirinha, então tudo funciona e cada um mostra o selo "Plus".
Ref: RN01, Cenário 1

**SELO-02** 🟡 Média
Dado o modo teste, quando o tutor toca no selo "Plus", então vê a folha informativa com "Conhecer o Plus" e "Continuar usando", e "Continuar usando" volta à tarefa.
Ref: RN01

**SELO-03** 🟢 Baixa
Dado que a folha da recompra já apareceu na sessão, quando o tutor toca de novo no selo da recompra, então a folha não reaparece.
Ref: RN05

**VITRINE-01** 🔴 Alta
Dado a tela Planos, então Grátis e Plus aparecem lado a lado com todos os recursos da tabela do PRD.
Ref: RN02, Cenário 2

**VITRINE-02** 🟡 Média
Dado o protótipo, então o preço aparece como "R$ 14,90 por mês (valor fictício)".
Ref: RN03

**VITRINE-03** 🟡 Média
Dado o Thor selecionado, então os exemplos usam "Thor" (ex.: "a ração do Thor chega antes de acabar").
Ref: RN04

**VITRINE-04** 🟢 Baixa
Dado a tela Planos, então a palavra "assinatura" não aparece ligada à recompra.
Ref: RN07

**MVP-01** 🔴 Alta
Dado o MVP e um tutor no Grátis, quando toca em "Ativar recompra", então vê a folha com "Assinar o Plus" e "Agora não", e a recompra não é ativada.
Ref: RN06, Cenário 3
