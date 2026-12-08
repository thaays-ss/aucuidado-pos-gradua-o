---
dependencies:["US06 Agendar a vacina pelo lembrete.teste.md", "US06 Agendar a vacina pelo lembrete.grillme.md"]
---

# 🚀 [Agendamento] Agendar a vacina atrasada pelo lembrete

**Eu, como** tutora da Mel (plano Grátis ou Plus),
**quero** agendar a vacina atrasada direto do lembrete,
**para que** eu resolva na hora, sem procurar clínica e horário em outro lugar.

> Origem: HU09 do [PRD v2](../08-aucuidado-prd-v2.md) · RF11, RF17 · RN08 · RM10 · CA12 do PRD 06
> Relacionadas: [US04](US04%20Registrar%20uma%20vacina.md) (registrar e encerrar agendamento) · US12 (atendimento público) · US19 (push)
> Grill-me: [US06 Agendar a vacina pelo lembrete.grillme.md](US06%20Agendar%20a%20vacina%20pelo%20lembrete.grillme.md) · Testes: [US06 Agendar a vacina pelo lembrete.teste.md](US06%20Agendar%20a%20vacina%20pelo%20lembrete.teste.md)

---

### 1. 💼 Contexto de Negócio (O Porquê)

Saber que a vacina está atrasada não resolve nada se o tutor precisa sair do app, procurar clínica, ligar e anotar o horário. O lembrete só cumpre o papel se levar à ação. Agendar a partir do lembrete, em 3 etapas, fecha o ciclo: o agendamento aparece no prontuário, o lembrete muda para "Agendada" e, depois da consulta, o registro encerra o agendamento (US04). A história cobre também banho, tosa, cuidados e passeios, que usam o mesmo fluxo.

### 🎨 Protótipo

Não há Figma. 🔗 [AuCuidado, Design de app mobile](https://claude.ai/artifact/RJKiLKW8tDW8hac6xFnNFU), fluxo **Agendar** ("Etapa X de 3"), atalho "Agendar" no Início, ação "Agendar" nos lembretes e detalhe do agendamento.

---

### 2. 🖥️ Fluxo de Funcionamento (O Quê)

*   **Acesso**: lembrete de vacina ou consulta › **"Agendar"**; Início › atalho "Agendar"; Prontuário › bloco Agendado.
*   **Perfil**: tutor. "Passeio e cuidadores" é do Plus no MVP (liberado no teste).
*   **Comportamento passo a passo**:
    *   *Passo 1*: Vindo do lembrete, o **motivo já vem preenchido** (ex.: "V10"). Pelo atalho, o tutor escolhe o motivo: Consultas, Vacinas, Banho, tosa e cuidados, Passeio e cuidadores.
    *   *Passo 2*: **Etapa 1 de 3 · Onde?** Lista de locais que oferecem o serviço, com bairro, distância e preço.
    *   *Passo 3*: **Etapa 2 de 3 · Quando?** Dias dos próximos 14 dias e horários livres. Sem horário no dia: *"Sem horários neste dia. O próximo livre é [dia, hora]."*
    *   *Passo 4*: **Etapa 3 de 3 · Revisar**: pet, serviço, local, data, hora e valor. "Confirmar agendamento".
    *   *Passo 5*: Confirmação: *"Agendado: [serviço] [do/da] [nome] em DD/MM às HHhMM, na [local]."* O lembrete passa a "Agendada para DD/MM" e o agendamento aparece no Prontuário.
    *   *Passo 6*: No detalhe do agendamento, "Reagendar" (volta à etapa 2) e "Cancelar agendamento" (com confirmação).
    *   Em todas as etapas, o link *"Procurando atendimento gratuito ou de baixo custo? Ver atendimento público"* leva à US12.

```mermaid
flowchart TD
  A[Lembrete: V10 atrasada] -->|Agendar| B[Etapa 1: Onde?]
  B --> C[Etapa 2: Quando?]
  C --> D{Horário livre?}
  D -->|Não| E[Mostra o próximo livre] --> C
  D -->|Sim| F[Etapa 3: Revisar]
  F -->|Confirmar| G[Agendado; lembrete Agendada; aparece no Prontuário]
  G -->|Reagendar| C
  G -->|Cancelar e confirmar| H[Lembrete volta a pendente]
```

---

### 3. 📊 Campos e Dados Envolvidos (Os Dados)

*   **Motivo** (escolha única, obrigatório): Consultas (Consulta de rotina, Retorno, Check-up), Vacinas (lista da espécie), Banho, tosa e cuidados (6 itens), Passeio e cuidadores (Plus).
*   **Local** (escolha única, obrigatório): nome, bairro, distância, preço.
*   **Data e horário** (obrigatórios): próximos 14 dias; das 8h às 18h, de 30 em 30 min; domingo fechado.
*   **Valor** (somente leitura): preço de referência do serviço × fator do local (e × porte em banho e tosa).
*   **Status do agendamento**: Agendado, Realizado, Cancelado.

---

### 4. 🛑 Regras de Negócio e Restrições (Os Limites)

*   **RN01**: Vindo de um lembrete, o motivo e o pet vêm preenchidos. O tutor pode trocar o motivo.
*   **RN02**: Só aparecem locais que oferecem o serviço escolhido e atendem a espécie do pet.
*   **RN03**: Datas dos próximos 14 dias; horários das 8h às 18h, de 30 em 30 min; domingo fechado. Sem horário no dia, o app mostra o próximo livre em até 15 dias.
*   **RN04**: Valor = preço de referência × fator do local; banho e tosa × porte (1 · 1,3 · 1,6); retorno = 0,5 × consulta; check-up = 1,8 × consulta.
*   **RN05**: Confirmar cria o agendamento, muda o lembrete para "Agendada para DD/MM" e mostra o agendamento no bloco "Agendado" do Prontuário.
*   **RN06**: Só um agendamento ativo por serviço e pet. Se já existir, o app avisa e oferece "Ver agendamento" ou "Reagendar".
*   **RN07**: Reagendar e cancelar ficam disponíveis até a data e hora marcadas. Cancelar pede confirmação e devolve o lembrete ao estado anterior (atrasado ou vencendo).
*   **RN08**: Depois da data, o agendamento não registrado continua no Prontuário como "Aconteceu? Registre a [vacina]", que abre a US04.
*   **RN09**: Passeio e cuidadores exigem o Plus no MVP; no teste, liberados com selo "Plus".
*   **RN10** *(MVP)*: Locais, horários e confirmação vêm da agenda real da clínica (RM10). O horário só é garantido depois da confirmação da clínica; até lá, o status é "Aguardando confirmação".
*   **RN11** *(MVP)*: Lembrete na véspera, por push (US19).

---

### 5. 🚨 Cenários de Erro e Exceções

*   **Sem horário no dia**: *"Sem horários neste dia. O próximo livre é [dia], às [hora]."*
*   **Sem horário em 15 dias** (novo): *"Este local não tem horários nos próximos 15 dias. Escolha outro local."*
*   **Já existe agendamento** (novo): *"[O/A] [nome] já tem [serviço] agendada para DD/MM."* com "Ver agendamento" e "Reagendar".
*   **Cancelar**: *"Cancelar [serviço] [do/da] [nome] em DD/MM?"* com "Cancelar agendamento" e "Voltar".
*   **Horário ocupado ao confirmar (MVP)**: *"Esse horário acabou de ser ocupado. Escolha outro."* e volta à etapa 2.
*   **Clínica recusou (MVP)**: *"A [clínica] não confirmou o horário. Escolha outro horário ou local."*

---

### 🧪 6. Critérios de Aceite (BDD - Gherkin)

#### Cenário 1: Agendar pelo lembrete
*   **Dado** o lembrete "V10 · Atrasada há 12 dias" da Mel.
*   **Quando** a tutora toca em "Agendar", escolhe a Clínica Veterinária Bem-Estar, o dia e as 10h00 e confirma.
*   **Então** vê *"Agendado: V10 da Mel em DD/MM às 10h00, na Clínica Veterinária Bem-Estar."*, e o lembrete passa a "Agendada para DD/MM".

#### Cenário 2: Dia sem horário
*   **Dado** a etapa 2 com um dia sem horários livres.
*   **Quando** a tutora toca nesse dia.
*   **Então** vê *"Sem horários neste dia. O próximo livre é [dia], às [hora]."*

#### Cenário 3: Cancelar
*   **Dado** a V10 da Mel agendada.
*   **Quando** a tutora toca em "Cancelar agendamento" e confirma.
*   **Então** o agendamento fica "Cancelado" e o lembrete volta a "Atrasada há X dias".

#### Cenário 4: Agendamento duplicado
*   **Dado** a V10 da Mel já agendada.
*   **Quando** a tutora tenta agendar a V10 de novo.
*   **Então** vê o aviso de agendamento existente com "Ver agendamento" e "Reagendar".

---

## 📎 Arquivos que acompanham a história
- [US06 Agendar a vacina pelo lembrete.grillme.md](US06%20Agendar%20a%20vacina%20pelo%20lembrete.grillme.md)
- [US06 Agendar a vacina pelo lembrete.teste.md](US06%20Agendar%20a%20vacina%20pelo%20lembrete.teste.md)
