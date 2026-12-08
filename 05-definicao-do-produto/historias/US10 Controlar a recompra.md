---
dependencies:["US10 Controlar a recompra.teste.md", "US10 Controlar a recompra.grillme.md"]
---

# 🚀 [Compras] Confirmar, adiar, alterar ou cancelar a recompra

**Eu, como** tutor (recompra é do Plus no MVP; liberada no teste),
**quero** ativar a recompra da ração e decidir antes de cada pedido se confirmo, adio, altero ou cancelo,
**para que** a ração nunca acabe e eu tenha controle sobre o que gasto.

> Origem: HU07 do [PRD v2](../08-aucuidado-prd-v2.md) · RF15, RF16 · RN06 · CA09 e CA10 do PRD 06 · meta "≤ 2 toques para confirmar uma recompra a partir do aviso"
> Relacionadas: [US07](US07%20Aviso%20antes%20da%20racao%20acabar.md) · [US08](US08%20Comparar%20o%20preco%20por%20kg.md) · US11 (pausa sem resposta) · US17 (Plus) · US18 (pagamento)
> Grill-me: [US10 Controlar a recompra.grillme.md](US10%20Controlar%20a%20recompra.grillme.md) · Testes: [US10 Controlar a recompra.teste.md](US10%20Controlar%20a%20recompra.teste.md)

---

### 1. 💼 Contexto de Negócio (O Porquê)

A recompra é a principal aposta de adesão do one-pager: os 3 tutores da pesquisa acharam útil a sugestão automática. Para funcionar, ela precisa ser cômoda e segura ao mesmo tempo: o pedido sai sozinho na hora certa, mas o tutor sempre sabe o que vai ser cobrado e decide antes. Para o Valdi, o argumento é economia; para a Juliana, tranquilidade.

### 🎨 Protótipo

Não há Figma. 🔗 [AuCuidado, Design de app mobile](https://claude.ai/artifact/RJKiLKW8tDW8hac6xFnNFU), telas **Configurar recompra**, **Aviso de recompra** (folha), bloco "Recompra do [nome]" e "Histórico de pedidos" em Compras, tela "Sobre esta demo" › "Simular aviso de recompra".

---

### 2. 🖥️ Fluxo de Funcionamento (O Quê)

*   **Acesso**: Ofertas › "Escolher" › "Ativar recompra"; Compras › bloco da recompra › "Gerenciar" e "Revisar recompra"; aviso de recompra (banner, lembrete, push no MVP).
*   **Perfil**: tutor. Plus no MVP; no teste, liberada com selo "Plus".
*   **Comportamento passo a passo**:
    *   *Passo 1*: Em **Configurar recompra**, o tutor escolhe a quantidade (1 a 5) e vê duração estimada, frete, total, data de entrega e pagamento. Toca em "Ativar recompra" (ou "Comprar só desta vez").
    *   *Passo 2*: O primeiro pedido é confirmado; a próxima data do pedido é calculada.
    *   *Passo 3*: **3 dias antes** de cada pedido, aparece o aviso com produto, quantidade, loja, valor total e data, e quatro ações: **Confirmar**, **Adiar**, **Alterar**, **Cancelar**.
    *   *Passo 4*: **Confirmar** mantém o pedido na data. **Adiar** move 3, 7 ou 14 dias. **Alterar** abre as ofertas para trocar produto, loja ou quantidade. **Cancelar** pede confirmação e desativa a recompra.
    *   *Passo 5*: Sem resposta, o pedido segue na data avisada (regras de pausa na US11).
    *   *Passo 6*: Recompra cancelada pode ser reativada com "Ativar de novo".

```mermaid
flowchart TD
  A[Ofertas: Escolher] --> B[Configurar: quantidade, total, data]
  B -->|Ativar recompra| C[Recompra ativa]
  C --> D[Aviso 3 dias antes]
  D -->|Confirmar| E[Pedido na data] --> C
  D -->|Adiar 3/7/14| C
  D -->|Alterar| A
  D -->|Cancelar e confirmar| F[Desativada] -->|Ativar de novo| B
  D -->|Sem resposta| G[US11]
```

---

### 3. 📊 Campos e Dados Envolvidos (Os Dados)

*   **Produto e loja** (da oferta escolhida), **quantidade** (1 a 5), **duração estimada** (dias), **frete**, **total** (R$ 0,00), **data do próximo pedido**, **data de entrega**, **pagamento** (simulado no protótipo; cartão salvo no MVP).
*   **Status**: Ativa, Pausada (US11), Desativada.
*   **Histórico**: pedidos com data, valor, loja e origem (recompra ou avulso).

---

### 4. 🛑 Regras de Negócio e Restrições (Os Limites)

*   **RN01**: Data do pedido = data em que a ração acaba − prazo da loja − 2 dias de folga, nunca antes de hoje.
*   **RN02**: Duração = peso do pacote × 1000 × quantidade ÷ consumo diário. Itens que não são ração têm duração fixa: antipulgas 90 dias, vermífugo 120, petisco 30, xampu 60.
*   **RN03**: Total = preço × quantidade + frete, no formato R$ 0,00.
*   **RN04**: O aviso aparece 3 dias antes de cada pedido, com produto, quantidade, loja, total e data.
*   **RN05**: Confirmar a partir do aviso leva no máximo 2 toques (abrir o aviso e "Confirmar recompra").
*   **RN06**: Adiar move a data em 3, 7 ou 14 dias e gera novo aviso 3 dias antes da nova data.
*   **RN07**: Alterar permite trocar produto, loja ou quantidade; a nova data é recalculada e mostrada antes de salvar.
*   **RN08**: Cancelar sempre pede confirmação e é reversível ("Ativar de novo").
*   **RN09**: Uma recompra ativa por produto e pet.
*   **RN10**: Sem resposta ao aviso, o pedido segue na data avisada, com as regras de pausa da US11.
*   **RN11**: Recompra é do Plus no MVP (US17); no teste, liberada com selo "Plus".
*   **RN12**: Mudar o perfil do pet de forma que a ração deixe de ser compatível troca a ração da recompra e avisa o tutor no próximo aviso.

---

### 5. 🚨 Cenários de Erro e Exceções

*   **Cancelar**: *"Cancelar a recompra da ração [do/da] [nome]? Você pode ativar de novo quando quiser."* com "Cancelar recompra" e "Voltar".
*   **Já existe recompra** (novo): *"[O/A] [nome] já tem recompra desta ração. Quer alterar a recompra atual?"*
*   **Ração trocada pelo perfil** (novo): *"Trocamos a ração da recompra [do/da] [nome] porque [ele/ela] mudou de fase de vida. Confira antes de confirmar."*
*   **Simular aviso sem recompra ativa** (demo): *"Ative uma recompra para simular o aviso."*

---

### 🧪 6. Critérios de Aceite (BDD - Gherkin)

#### Cenário 1: Ativar recompra
*   **Dado** a oferta escolhida da ração do Thor.
*   **Quando** o tutor escolhe quantidade 2 e toca em "Ativar recompra".
*   **Então** a recompra fica "Ativa" e o bloco mostra o total e a data do próximo pedido.

#### Cenário 2: Aviso e confirmação em 2 toques
*   **Dado** uma recompra ativa a 3 dias do pedido (ou "Simular aviso de recompra").
*   **Quando** o tutor abre o aviso e toca em "Confirmar recompra".
*   **Então** o pedido fica confirmado para a data avisada.

#### Cenário 3: Adiar
*   **Dado** o aviso de recompra.
*   **Quando** o tutor toca em "Adiar" e escolhe 7 dias.
*   **Então** a data do pedido avança 7 dias.

#### Cenário 4: Cancelar e reativar
*   **Dado** o aviso.
*   **Quando** o tutor toca em "Cancelar" e confirma.
*   **Então** a recompra fica "Desativada" com "Ativar de novo"; ao tocar, volta à configuração.

---

## 📎 Arquivos que acompanham a história
- [US10 Controlar a recompra.grillme.md](US10%20Controlar%20a%20recompra.grillme.md)
- [US10 Controlar a recompra.teste.md](US10%20Controlar%20a%20recompra.teste.md)
