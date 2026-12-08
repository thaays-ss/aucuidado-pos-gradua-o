# Testes · US15 Consentimento e privacidade (MVP)

História: [US15 Consentimento e privacidade.md](US15%20Consentimento%20e%20privacidade.md) · Grill-me: [US15 Consentimento e privacidade.grillme.md](US15%20Consentimento%20e%20privacidade.grillme.md)

## Seams

| Seam | O que observa |
|---|---|
| **REGISTRO** | Registro e exibição dos consentimentos |
| **PEDIDO** | Pedido no momento de uso |
| **REVOGA** | Revogação e efeitos |
| **POLITICA** | Mudança de versão |
| **SEG** | Proteção dos dados |

## Matriz de rastreabilidade

| Regra / Cenário | Casos |
|---|---|
| RN01 | POLITICA-01 |
| RN02 | REGISTRO-01 |
| RN03 · Cenário 1 | REGISTRO-02 |
| RN04 | PEDIDO-01, PEDIDO-02 |
| RN05 · Cenário 2 | REVOGA-01 |
| RN06 · Cenário 2 | REVOGA-02, REVOGA-03 |
| RN07 | REVOGA-04 |
| RN08 · Cenário 3 | POLITICA-02, POLITICA-03 |
| RN09 | SEG-01, SEG-02 |

## Casos de teste

**REGISTRO-01** 🔴 Alta
Dado o aceite inicial, então fica registrado tipo, versão da política, data e hora.
Ref: RN02

**REGISTRO-02** 🔴 Alta
Dado uma conta nova, então Privacidade mostra só dados do pet ativo; localização, parceiros, comunicações e análises desligados.
Ref: RN03, Cenário 1

**PEDIDO-01** 🟡 Média
Dado o primeiro acesso a Atendimento público, então o app pede localização com explicação e oferece "Usar meu CEP".
Ref: RN04

**PEDIDO-02** 🔴 Alta
Dado a primeira compra com a PetMais Online, então o app pede autorização para compartilhar dados com ela antes de concluir.
Ref: RN04

**REVOGA-01** 🔴 Alta
Dado a autorização da PetMais Online, quando o tutor desliga em Privacidade, então a revogação vale na hora, em um toque.
Ref: RN05, Cenário 2

**REVOGA-02** 🟡 Média
Dado a autorização revogada, quando o tutor tenta comprar com a PetMais Online, então a autorização é pedida de novo.
Ref: RN06

**REVOGA-03** 🟡 Média
Dado a localização revogada, quando o tutor abre Atendimento público, então o app usa o CEP do endereço ou pede o CEP.
Ref: RN06

**REVOGA-04** 🟡 Média
Dado o tutor tentando revogar dados do pet, então vê a explicação com "Excluir conta" e "Voltar".
Ref: RN07

**POLITICA-01** 🟢 Baixa
Dado as telas de consentimento e Minha conta, então os links da política e dos termos estão visíveis.
Ref: RN01

**POLITICA-02** 🔴 Alta
Dado uma nova versão da política, quando o tutor abre o app, então vê o resumo e precisa aceitar para continuar.
Ref: RN08, Cenário 3

**POLITICA-03** 🟡 Média
Dado o tutor sem aceitar a nova política, então só consegue exportar ou excluir os dados.
Ref: RN08

**SEG-01** 🔴 Alta
Dado dados de saúde do pet, então eles trafegam e ficam armazenados criptografados (verificação técnica).
Ref: RN09

**SEG-02** 🟡 Média
Dado uma análise de dados interna, então ela não contém nome, e-mail, endereço nem identificadores do tutor.
Ref: RN09
