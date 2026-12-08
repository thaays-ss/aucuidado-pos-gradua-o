---
dependencies:["US13 Conhecer o Plus.teste.md", "US13 Conhecer o Plus.grillme.md"]
---

# 🚀 [Planos] Conhecer o Plus antes de pagar

**Eu, como** tutor no plano Grátis,
**quero** entender o que o Plus oferece e quanto custa antes de pagar,
**para que** eu decida se vale a pena.

> Origem: HU14 do [PRD v2](../08-aucuidado-prd-v2.md) · RF21 · AJ01 · seção 4 (planos) · CA16 · métrica "interesse no Plus"
> Relacionadas: [US02](US02%20Alternar%20entre%20varios%20pets.md) · [US04](US04%20Registrar%20uma%20vacina.md) · [US10](US10%20Controlar%20a%20recompra.md) · US17 (assinar)
> Grill-me: [US13 Conhecer o Plus.grillme.md](US13%20Conhecer%20o%20Plus.grillme.md) · Testes: [US13 Conhecer o Plus.teste.md](US13%20Conhecer%20o%20Plus.teste.md)

---

### 1. 💼 Contexto de Negócio (O Porquê)

O modelo do AuCuidado tem o plano Grátis e o Plus (R$ 14,90 por mês, hipótese). No MVP, mais de um pet, recompra, foto da carteirinha, plano de saúde e passeios ficam no Plus. No teste do protótipo, tudo fica liberado para não atrapalhar as tarefas, e o Plus aparece como vitrine, para medir o interesse. O tutor precisa entender o que ganha sem se sentir enganado ou bloqueado.

### 🎨 Protótipo

Não há Figma. 🔗 [AuCuidado, Design de app mobile](https://claude.ai/artifact/RJKiLKW8tDW8hac6xFnNFU), tela **Planos**, folha **"Disponível no AuCuidado Plus"**, "Seu plano" na Comunidade e "Plano" em Minha conta.

---

### 2. 🖥️ Fluxo de Funcionamento (O Quê)

*   **Acesso**: Comunidade › "Seu plano" › "Ver planos"; Pet › Minha conta › "Plano"; selo "Plus" nos recursos pagos.
*   **Perfil**: tutor.
*   **Comportamento passo a passo**:
    *   *Passo 1*: A tela **Planos** compara Grátis e Plus lado a lado, com preço e lista de recursos (tabela da seção 4 do PRD).
    *   *Passo 2*: Cada recurso do Plus usa um exemplo do pet do tutor (ex.: *"Recompra: a ração do Thor chega antes de acabar."*).
    *   *Passo 3*: **No teste**: os recursos do Plus funcionam normalmente, com um selo "Plus". Tocar no selo abre a folha *"Este recurso faz parte do AuCuidado Plus"* com "Conhecer o Plus" e "Continuar usando". O botão da tela Planos é "Conhecer o Plus" e não cobra nada.
    *   *Passo 4*: **No MVP**: tocar em um recurso do Plus sem assinatura abre a mesma folha, com "Assinar o Plus" (US17) e "Agora não".

---

### 3. 📊 Campos e Dados Envolvidos (Os Dados)

*   **Plano atual** (Grátis ou Plus).
*   **Preço do Plus**: R$ 14,90 por mês (hipótese; "valor fictício" no protótipo).
*   **Recursos por plano**: conforme a tabela da seção 4 do PRD v2.

---

### 4. 🛑 Regras de Negócio e Restrições (Os Limites)

*   **RN01**: No teste, nenhum recurso é bloqueado; o selo "Plus" só informa.
*   **RN02**: A comparação mostra todos os recursos dos dois planos, com o preço do Plus e a indicação "por mês".
*   **RN03**: No protótipo, o preço aparece como "R$ 14,90 por mês (valor fictício)".
*   **RN04**: Os exemplos usam o nome e os dados do pet selecionado.
*   **RN05**: A folha do Plus aparece no máximo uma vez por recurso por sessão (não interrompe a tarefa toda vez).
*   **RN06** *(MVP)*: Recurso do Plus sem assinatura abre a folha com "Assinar o Plus" e "Agora não"; a tarefa não continua sem o Plus.
*   **RN07**: O texto nunca usa "assinatura" para recompra (manual de voz e tom); "assinar" vale só para o plano.

---

### 5. 🚨 Cenários de Erro e Exceções

*   **Folha (teste)**: *"Este recurso faz parte do AuCuidado Plus. Na demo, ele está liberado para você experimentar."* com "Conhecer o Plus" e "Continuar usando".
*   **Folha (MVP)**: *"Este recurso faz parte do AuCuidado Plus."* com "Assinar o Plus" e "Agora não".

---

### 🧪 6. Critérios de Aceite (BDD - Gherkin)

#### Cenário 1: Recurso Plus liberado no teste
*   **Dado** o protótipo em modo teste.
*   **Quando** o tutor toca em "Adicionar outro pet".
*   **Então** o cadastro abre normalmente e o botão mostra o selo "Plus".

#### Cenário 2: Comparar planos
*   **Dado** a tela Planos.
*   **Então** o tutor vê Grátis (R$ 0,00) e Plus (R$ 14,90 por mês, valor fictício) com os recursos de cada um e exemplos com o nome do pet.

#### Cenário 3: Bloqueio no MVP
*   **Dado** o MVP e um tutor no Grátis.
*   **Quando** toca em "Ativar recompra".
*   **Então** vê a folha do Plus com "Assinar o Plus" e "Agora não", e a recompra não é ativada.

---

## 📎 Arquivos que acompanham a história
- [US13 Conhecer o Plus.grillme.md](US13%20Conhecer%20o%20Plus.grillme.md)
- [US13 Conhecer o Plus.teste.md](US13%20Conhecer%20o%20Plus.teste.md)
