---
dependencies:["US04 Registrar uma vacina.teste.md", "US04 Registrar uma vacina.grillme.md"]
---

# 🚀 [Prontuário] Registrar uma vacina em poucos toques

**Eu, como** tutor (plano Grátis ou Plus; foto da carteirinha é do Plus no MVP),
**quero** registrar uma vacina em poucos toques, digitando ou pela foto da carteirinha,
**para que** o prontuário do meu pet fique atualizado e eu seja lembrado da próxima dose.

> Origem: HU04 do [PRD v2](../08-aucuidado-prd-v2.md) · RF07, RF09, RF10, RF11, RF19 · RN04 (vacinas) · CA04 e CA06 do PRD 06 · meta de eficiência "≤ 5 toques"
> Relacionadas: [US03](US03%20Ver%20o%20historico%20de%20saude.md) (prontuário) · US06 (agendar vacina) · US13 (Plus) · US20 (ave e peixe)
> Grill-me: [US04 Registrar uma vacina.grillme.md](US04%20Registrar%20uma%20vacina.grillme.md) · Testes: [US04 Registrar uma vacina.teste.md](US04%20Registrar%20uma%20vacina.teste.md)

---

### 1. 💼 Contexto de Negócio (O Porquê)

A vacina é o registro de saúde mais frequente e o que mais gera lembretes. Se registrar for trabalhoso, o tutor deixa para depois, o prontuário fica desatualizado e os lembretes perdem a confiança. A meta do teste é registrar uma vacina a partir do Início em até 5 toques.

Para o Seu Valdi, que leva o Thor à campanha de vacinação, basta tocar no atalho, escolher a vacina e salvar. Para a Juliana, que tem a carteirinha cheia de selos, a foto da carteirinha traz várias vacinas de uma vez, para ela só conferir.

### 🎨 Protótipo

Não há Figma. O protótipo é o app navegável: 🔗 [AuCuidado, Design de app mobile](https://claude.ai/artifact/RJKiLKW8tDW8hac6xFnNFU), atalho **"Registrar vacina"** no Início, folha "Registrar" no Prontuário, formulário de Vacina e fluxo **Foto da carteirinha**.

*Sem prints nesta versão. Textos citados vêm do protótipo de 28/11, exceto os marcados como "novo".*

---

### 2. 🖥️ Fluxo de Funcionamento (O Quê)

*   **Acesso**: Início › atalho **"Registrar vacina"**; Prontuário › "Registrar" › Vacina ou Foto da carteirinha; lembrete de vacina › "Registrar".
*   **Perfil**: tutor. Foto da carteirinha: Plus no MVP, liberada no teste (com selo "Plus"); só para cão e gato.
*   **Caminho mínimo (3 toques)**:
    *   *Toque 1*: "Registrar vacina" no Início.
    *   *Toque 2*: escolher a vacina na lista da espécie (ex.: V10).
    *   *Toque 3*: **"Salvar"**. A data vem como hoje e a próxima dose é calculada.
*   **Depois de salvar**: o app volta à tela de origem e mostra *"V10 do Thor registrada. Próxima dose em MM/AAAA."* O lembrete da vacina passa a "Em dia".
*   **Foto da carteirinha**:
    *   *Passo 1*: "Registrar" › "Foto da carteirinha" › tirar ou escolher a foto.
    *   *Passo 2*: o app lê as vacinas e datas e mostra uma lista para **conferir**, com cada item editável e removível.
    *   *Passo 3*: "Salvar vacinas" grava os itens conferidos. A foto fica anexada.

```mermaid
flowchart TD
  A[Início: Registrar vacina] --> B[Escolher vacina]
  B --> C[Data = hoje; próxima dose calculada]
  C -->|Salvar| D{Mesma vacina na mesma data?}
  D -->|Sim| E[Aviso: já registrada]
  D -->|Não| F{Existe agendamento dessa vacina?}
  F -->|Sim| G[Registrar e encerrar agendamento]
  F -->|Não| H[Registro salvo]
  G --> H
  H --> I[Volta à origem; toast; lembrete Em dia]
  J[Registrar: Foto da carteirinha] --> K{Leu a foto?}
  K -->|Não| L[Tirar outra foto ou Registrar à mão]
  K -->|Sim| M[Conferir lista] -->|Salvar vacinas| H
```

---

### 3. 📊 Campos e Dados Envolvidos (Os Dados)

*   **Vacina** (escolha única, obrigatória): Cão: V10, Antirrábica, Gripe canina, Giárdia, Leishmaniose. Gato: V4, V5, Antirrábica. Todas as espécies: **"Outra vacina"** (nome em texto, obrigatório).
*   **Data da aplicação** (data, obrigatória, padrão **hoje**, não pode ser futura).
*   **Próxima dose** (data, sugerida automaticamente, editável; não pode ser antes da aplicação). Em "Outra vacina", sem sugestão.
*   **Local** (texto, opcional, com "Usar [veterinário do pet]").
*   **Valor** (moeda, opcional; mostra o preço de referência, ex.: "R$ 110,00").
*   **Observações** (texto, opcional).
*   **Foto da carteirinha** (imagem): anexada aos registros criados por ela.

---

### 4. 🛑 Regras de Negócio e Restrições (Os Limites)

*   **RN01**: O caminho mínimo tem 3 toques: atalho, vacina e "Salvar". Data padrão hoje; demais campos opcionais.
*   **RN02**: A lista de vacinas depende da espécie (seção 3). Ave, peixe e outros só têm "Outra vacina", com próxima dose manual, até a US20.
*   **RN03**: Próxima dose sugerida para **adultos**: +1 ano. Para **filhotes**: V10 (cão) e V4 (gato) em série de 3 doses com 21 dias entre elas; depois da 3ª, reforço em +1 ano. Valores **[Pendente: validação veterinária]**.
*   **RN04**: A data da aplicação não pode ser futura, e a próxima dose não pode ser antes da aplicação.
*   **RN05**: Mesma vacina na mesma data é bloqueada como duplicada. Mesma vacina em outra data é uma nova dose e passa a definir a próxima dose.
*   **RN06**: Se houver agendamento futuro da mesma vacina, o app oferece "Registrar e encerrar agendamento", que grava o registro e marca o agendamento como "Realizado".
*   **RN07**: Depois de salvar, o app volta à tela de origem, mostra a confirmação com a próxima dose e atualiza o lembrete da vacina para "Em dia · próxima em MM/AAAA".
*   **RN08**: A foto da carteirinha só aceita cão e gato. A leitura gera uma lista para conferir; **nada é salvo sem a confirmação do tutor**. A foto fica anexada aos registros criados.
*   **RN09**: Se a foto não puder ser lida, o app avisa e oferece "Tirar outra foto" ou "Registrar à mão". A foto não é salva.
*   **RN10**: Na foto, cada vacina lida passa pelas mesmas validações (RN04 e RN05). Itens com erro aparecem marcados e não são salvos até serem corrigidos ou removidos.
*   **RN11** *(MVP)*: Foto da carteirinha exige o Plus. No teste, fica liberada, com selo "Plus". A leitura no MVP é automática, sempre com conferência.

---

### 5. 🚨 Cenários de Erro e Exceções

*   **Data futura** (protótipo): *"Confira a data: a vacina não pode ter sido aplicada no futuro. Para marcar uma data futura, use Agendar."*
*   **Próxima dose antes da aplicação** (protótipo): *"Confira a próxima dose: ela não pode ser antes da data da aplicação."*
*   **Vacina não escolhida** (novo): *"Escolha a vacina para continuar."*
*   **"Outra vacina" sem nome** (novo): *"Falta escrever o nome da vacina."*
*   **Duplicada** (protótipo): *"Essa vacina já está registrada nesta data."*
*   **Agendamento existente** (protótipo): *"Já existe um agendamento de [vacina] para [o/a] [nome] em DD/MM."* com "Registrar e encerrar agendamento" e "Só registrar".
*   **Foto ilegível** (novo): *"Não conseguimos ler a carteirinha. Tente com mais luz e a página inteira na foto."* com "Tirar outra foto" e "Registrar à mão".
*   **Foto de espécie sem suporte** (novo): *"A leitura da carteirinha funciona só para cães e gatos por enquanto."*

---

### 🧪 6. Critérios de Aceite (BDD - Gherkin)

#### Cenário 1: Registro em 3 toques
*   **Dado** que o tutor está no Início do Thor (cão adulto).
*   **Quando** toca em "Registrar vacina", escolhe "V10" e toca em "Salvar".
*   **Então** volta ao Início, vê *"V10 do Thor registrada. Próxima dose em [mês/ano de daqui a 1 ano]."*, o registro aparece no topo do Prontuário e o lembrete da V10 fica "Em dia".

#### Cenário 2: Série de filhote
*   **Dado** um cão filhote sem V10 registrada.
*   **Quando** o tutor registra a 1ª V10 hoje.
*   **Então** a próxima dose sugerida é daqui a 21 dias; depois da 3ª dose, a sugestão passa a +1 ano.

#### Cenário 3: Data futura
*   **Dado** o formulário de vacina.
*   **Quando** o tutor escolhe a data de amanhã e toca em "Salvar".
*   **Então** vê *"Confira a data: a vacina não pode ter sido aplicada no futuro. Para marcar uma data futura, use Agendar."* e nada é gravado.

#### Cenário 4: Vacina duplicada
*   **Dado** uma Antirrábica do Thor registrada hoje.
*   **Quando** o tutor registra outra Antirrábica com a data de hoje.
*   **Então** vê *"Essa vacina já está registrada nesta data."* e nada é gravado.

#### Cenário 5: Encerrar agendamento
*   **Dado** uma V10 do Thor agendada para hoje.
*   **Quando** o tutor registra a V10 e toca em "Registrar e encerrar agendamento".
*   **Então** o registro é salvo e o agendamento aparece como "Realizado".

#### Cenário 6: Foto da carteirinha com conferência
*   **Dado** um gato e uma foto legível da carteirinha.
*   **Quando** o tutor envia a foto.
*   **Então** vê a lista lida (ex.: V4 e Antirrábica, com datas), pode editar ou remover itens e só ao tocar em "Salvar vacinas" os registros são criados, com a foto anexada.

#### Cenário 7: Foto ilegível
*   **Dado** uma foto borrada.
*   **Quando** o tutor envia a foto.
*   **Então** vê *"Não conseguimos ler a carteirinha…"* com "Tirar outra foto" e "Registrar à mão", e nada é salvo.

---

## 📎 Arquivos que acompanham a história
- [US04 Registrar uma vacina.grillme.md](US04%20Registrar%20uma%20vacina.grillme.md)
- [US04 Registrar uma vacina.teste.md](US04%20Registrar%20uma%20vacina.teste.md)
