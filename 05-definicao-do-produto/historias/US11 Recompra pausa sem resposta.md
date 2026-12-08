---
dependencies:["US11 Recompra pausa sem resposta.teste.md", "US11 Recompra pausa sem resposta.grillme.md"]
---

# 🚀 [Compras] Recompra pausa sem resposta

**Eu, como** tutor com recompra ativa (Plus no MVP; liberada no teste),
**quero** que a recompra pare se eu ficar sem responder aos avisos,
**para que** eu não pague por pedidos que não quero.

> Origem: HU12 do [PRD v2](../08-aucuidado-prd-v2.md) · RF16 · RN06 · RM15 · ajuste AJ04 · CA15
> Relacionadas: [US10](US10%20Controlar%20a%20recompra.md) · US18 (pagamento) · US19 (push)
> Grill-me: [US11 Recompra pausa sem resposta.grillme.md](US11%20Recompra%20pausa%20sem%20resposta.grillme.md) · Testes: [US11 Recompra pausa sem resposta.teste.md](US11%20Recompra%20pausa%20sem%20resposta.teste.md)

---

### 1. 💼 Contexto de Negócio (O Porquê)

O pedido automático é o que torna a recompra prática, mas também é o maior risco do produto: pedidos seguidos sem nenhuma reação do tutor podem virar cobrança sem consentimento (o tutor mudou de ração, o pet faleceu, ele trocou de celular). A regra decidida no PRD é seguir com o pedido na data avisada, mas **pausar depois de 2 pedidos seguidos sem resposta** e pedir confirmação para continuar.

### 🎨 Protótipo

Não há Figma. 🔗 [AuCuidado, Design de app mobile](https://claude.ai/artifact/RJKiLKW8tDW8hac6xFnNFU), bloco "Recompra do [nome]" em Compras e folha de aviso de recompra. O estado "Pausada" é novo (AJ04); hoje o protótipo faz até 3 pedidos automáticos.

---

### 2. 🖥️ Fluxo de Funcionamento (O Quê)

*   **Acesso**: Compras › bloco da recompra; aviso de recompra; push e e-mail no MVP.
*   **Perfil**: tutor com recompra ativa.
*   **Comportamento passo a passo**:
    *   *Passo 1*: A cada pedido, o app verifica se o tutor **interagiu** com a recompra desde o pedido anterior.
    *   *Passo 2*: Se não interagiu, o pedido segue na data e o contador de "pedidos sem resposta" aumenta.
    *   *Passo 3*: Quando o contador chega a **2**, o próximo pedido **não é feito**: a recompra fica **"Pausada"**.
    *   *Passo 4*: O bloco e o aviso mostram *"A recompra da ração [do/da] [nome] está pausada. Quer continuar?"* com **"Continuar recompra"** e **"Cancelar"**.
    *   *Passo 5*: "Continuar recompra" recalcula a próxima data a partir de hoje e zera o contador. "Cancelar" desativa (US10).
    *   *Passo 6* (MVP): ao pausar, o tutor recebe push e e-mail.

```mermaid
flowchart TD
  A[Data do pedido] --> B{Interagiu desde o último pedido?}
  B -->|Sim| C[Pedido feito; contador = 0]
  B -->|Não| D{Contador já é 2?}
  D -->|Não| E[Pedido feito; contador +1]
  D -->|Sim| F[Pausada; nenhum pedido]
  F -->|Continuar recompra| G[Nova data a partir de hoje; contador = 0]
  F -->|Cancelar| H[Desativada]
```

---

### 3. 📊 Campos e Dados Envolvidos (Os Dados)

*   **Contador de pedidos sem resposta** (0, 1 ou 2), por recompra.
*   **Status**: Ativa, Pausada, Desativada.
*   **Data da pausa**.

---

### 4. 🛑 Regras de Negócio e Restrições (Os Limites)

*   **RN01**: Conta como **interação**: confirmar, adiar, alterar ou abrir o aviso ou a tela da recompra e tocar em qualquer ação. Só ver o banner não conta.
*   **RN02**: Pedido feito sem interação desde o anterior soma 1 ao contador. Qualquer interação zera o contador.
*   **RN03**: Com o contador em 2, o pedido seguinte não é feito e a recompra fica "Pausada".
*   **RN04**: Recompra pausada não gera pedidos nem cobranças. O lembrete de ração (US07) volta a funcionar normalmente.
*   **RN05**: "Continuar recompra" calcula a próxima data a partir de hoje (US10, RN01) e zera o contador.
*   **RN06**: Pausada pode ser cancelada a qualquer momento; não existe pausa por tempo indeterminado sem aviso visível.
*   **RN07** *(MVP)*: Ao pausar, o tutor recebe push e e-mail (RM15) com o motivo e o atalho para continuar.
*   **RN08**: A pausa vale por recompra: se o tutor tem duas recompras, cada uma tem seu contador.

---

### 5. 🚨 Cenários de Erro e Exceções

*   **Pausada**: *"A recompra da ração [do/da] [nome] está pausada. Quer continuar?"* com "Continuar recompra" e "Cancelar".
*   **Motivo** (novo, abaixo do título): *"Pausamos depois de 2 pedidos seguidos sem resposta, para você não receber nada que não queira."*
*   **E-mail (MVP)** (novo): assunto *"Pausamos a recompra da ração [do/da] [nome]"*.

---

### 🧪 6. Critérios de Aceite (BDD - Gherkin)

#### Cenário 1: Pausa depois de 2 pedidos sem resposta
*   **Dado** uma recompra ativa e 2 pedidos seguidos feitos sem interação.
*   **Quando** chega a data do 3º pedido.
*   **Então** o pedido não é feito, a recompra fica "Pausada" e aparece *"A recompra da ração do Thor está pausada. Quer continuar?"*

#### Cenário 2: Interação zera o contador
*   **Dado** 1 pedido feito sem resposta.
*   **Quando** o tutor adia o aviso seguinte.
*   **Então** o contador volta a 0.

#### Cenário 3: Continuar
*   **Dado** a recompra pausada.
*   **Quando** o tutor toca em "Continuar recompra".
*   **Então** a recompra volta a "Ativa", com a próxima data calculada a partir de hoje.

---

## 📎 Arquivos que acompanham a história
- [US11 Recompra pausa sem resposta.grillme.md](US11%20Recompra%20pausa%20sem%20resposta.grillme.md)
- [US11 Recompra pausa sem resposta.teste.md](US11%20Recompra%20pausa%20sem%20resposta.teste.md)
