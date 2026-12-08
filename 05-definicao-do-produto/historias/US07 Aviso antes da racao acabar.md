---
dependencies:["US07 Aviso antes da racao acabar.teste.md", "US07 Aviso antes da racao acabar.grillme.md"]
---

# 🚀 [Compras] Ser avisado antes de a ração acabar

**Eu, como** tutor (plano Grátis ou Plus),
**quero** ser avisado antes de a ração do meu pet acabar,
**para que** eu não seja pego de surpresa e não precise comprar às pressas.

> Origem: HU06 do [PRD v2](../08-aucuidado-prd-v2.md) · RF14, RF24 · RN05 · jornadas Valdi e Juliana (momento de Evasão)
> Relacionadas: [US01](US01%20Cadastrar%20o%20pet%20com%20o%20essencial.md) (passo 7, alimentação) · US08 (ofertas) · US10 (recompra) · US19 (push)
> Grill-me: [US07 Aviso antes da racao acabar.grillme.md](US07%20Aviso%20antes%20da%20racao%20acabar.grillme.md) · Testes: [US07 Aviso antes da racao acabar.teste.md](US07%20Aviso%20antes%20da%20racao%20acabar.teste.md)

---

### 1. 💼 Contexto de Negócio (O Porquê)

Nas jornadas das duas personas, o momento crítico é a Evasão: a ração acaba antes do esperado, o tutor compra no mercado mais perto e qualquer relação com a loja se perde. Avisar com antecedência, a partir do consumo do próprio pet, é o gatilho para a compra planejada e para a recompra (US10). Esta história cobre a previsão e o aviso; a comparação de ofertas fica na US08.

### 🎨 Protótipo

Não há Figma. 🔗 [AuCuidado, Design de app mobile](https://claude.ai/artifact/RJKiLKW8tDW8hac6xFnNFU), bloco **"Recompra do [nome]"** na aba Compras (estado "ração acompanhada"), lembretes de ração e banner do Início.

---

### 2. 🖥️ Fluxo de Funcionamento (O Quê)

*   **Acesso**: aba Compras › bloco da ração; central de lembretes; banner no Início.
*   **Perfil**: tutor, Grátis ou Plus. Só para pets com alimentação "Ração" ou "Mista" e dados da ração informados.
*   **Comportamento passo a passo**:
    *   *Passo 1*: Com a ração informada (passo 7 do cadastro ou edição no Perfil), o app calcula quantos dias faltam.
    *   *Passo 2*: O bloco da ração em Compras mostra a ração, o estado e *"Acaba em cerca de X dias"*.
    *   *Passo 3*: Faltando 7 dias ou menos, o lembrete fica "Vencendo" e aparece na central e no Início, com **"Ver ofertas"** (US08).
    *   *Passo 4*: Quando o tutor comprar fora do app, ele toca em **"Já comprei"** e informa a data e o tamanho do pacote; a contagem recomeça.
    *   *Passo 5*: Se a recompra estiver ativa (US10), o bloco mostra a data do próximo pedido em vez do aviso.

```mermaid
flowchart TD
  A[Ração informada] --> B[Calcula dias restantes]
  B --> C{Quantos dias?}
  C -->|Mais de 7| D[Em dia]
  C -->|7 ou menos| E[Vencendo: lembrete e banner]
  C -->|0 ou menos| F[Atrasada: acabou há N dias]
  E -->|Ver ofertas| G[US08]
  E -->|Já comprei| H[Informa data e pacote] --> B
  F -->|Já comprei| H
```

---

### 3. 📊 Campos e Dados Envolvidos (Os Dados)

*   **Ração** (produto do catálogo ou "Outra"), **tamanho do pacote** (0,1 a 50 kg), **gramas por dia** (opcional), **data da última compra** (não futura). Vêm do passo 7 do cadastro.
*   **Consumo diário** (calculado): gramas informados ou peso × fator (RN02).
*   **Dias restantes** e **estado** (Em dia, Vencendo, Atrasada), calculados.
*   **"Já comprei"**: data da compra (padrão hoje) e tamanho do pacote (padrão o último).

---

### 4. 🛑 Regras de Negócio e Restrições (Os Limites)

*   **RN01**: A previsão só existe com alimentação "Ração" ou "Mista" e com pacote e data da última compra informados. Sem esses dados, o bloco convida a informar a ração (abre o passo 7 do cadastro).
*   **RN02**: Consumo diário = gramas informados. Sem esse dado, peso × fator: cão filhote 25, adulto 15, idoso 12; gato filhote 20, adulto 12, idoso 12. Na alimentação "Mista", usa metade do consumo. **[Pendente: validação veterinária]**
*   **RN03**: Restante = pacote em gramas − consumo × dias desde a compra. Dias restantes = restante ÷ consumo, arredondado para baixo.
*   **RN04**: Estados: mais de 7 dias, "Em dia"; de 1 a 7, "Vencendo"; 0 ou menos, "Atrasada · acabou há N dias".
*   **RN05**: Em "Vencendo" ou "Atrasada", o lembrete aparece na central e no Início, com "Ver ofertas" e "Já comprei". O banner do Início aparece no máximo 1 vez por sessão.
*   **RN06**: "Já comprei" registra a nova compra e recomeça a contagem. A data não pode ser futura.
*   **RN07**: Mudar peso, idade ou gramas por dia recalcula a previsão na hora.
*   **RN08**: Com recompra ativa (US10), o lembrete de ração dá lugar ao aviso de recompra; o bloco mostra a data do próximo pedido.
*   **RN09**: Pets com alimentação "Natural", "Informar depois" ou espécies sem fator (ave, peixe, outros, até a US20) não têm previsão, a menos que o tutor informe os gramas por dia.
*   **RN10** *(MVP)*: Aviso por push quando a ração entra em "Vencendo" (US19).

---

### 5. 🚨 Cenários de Erro e Exceções

*   **Sem dados da ração** (novo): *"Informe a ração [do/da] [nome] para saber quando ela vai acabar."* com "Informar ração".
*   **Data futura em "Já comprei"** (novo): *"Confira a data: a compra não pode ser no futuro."*
*   **Pacote fora da faixa**: *"Confira o pacote: use um valor entre 0,1 e 50 kg."*
*   **Vencendo**: *"A ração [do/da] [nome] acaba em cerca de X dias."*
*   **Atrasada**: *"A ração [do/da] [nome] acabou há N dias."* (sem culpa, sem "!")

---

### 🧪 6. Critérios de Aceite (BDD - Gherkin)

#### Cenário 1: Aviso com 7 dias
*   **Dado** o Thor (cão adulto, 20 kg, sem gramas informados) com pacote de 10,1 kg comprado há 27 dias.
*   **Quando** o tutor abre a aba Compras.
*   **Então** vê *"A ração do Thor acaba em cerca de 6 dias."*, estado "Vencendo", com "Ver ofertas" e "Já comprei". (consumo 300 g/dia; restante 10.100 − 8.100 = 2.000 g; 2.000 ÷ 300 = 6,7, arredondado para 6)

#### Cenário 2: Já comprei
*   **Dado** a ração do Thor em "Vencendo".
*   **Quando** o tutor toca em "Já comprei" e confirma hoje e 10,1 kg.
*   **Então** o estado volta a "Em dia" e o lembrete some.

#### Cenário 3: Sem dados
*   **Dado** um pet que pulou o passo 7.
*   **Quando** o tutor abre Compras.
*   **Então** vê *"Informe a ração do [nome] para saber quando ela vai acabar."*

#### Cenário 4: Recompra ativa
*   **Dado** uma recompra ativa da ração do Thor.
*   **Então** o bloco mostra a data do próximo pedido e não há lembrete de ração separado.

---

## 📎 Arquivos que acompanham a história
- [US07 Aviso antes da racao acabar.grillme.md](US07%20Aviso%20antes%20da%20racao%20acabar.grillme.md)
- [US07 Aviso antes da racao acabar.teste.md](US07%20Aviso%20antes%20da%20racao%20acabar.teste.md)
