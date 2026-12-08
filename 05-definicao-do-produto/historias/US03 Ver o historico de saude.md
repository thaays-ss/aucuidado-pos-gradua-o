---
dependencies:["US03 Ver o historico de saude.teste.md", "US03 Ver o historico de saude.grillme.md"]
---

# 🚀 [Prontuário] Ver o histórico de saúde em um só lugar

**Eu, como** tutora preocupada com a saúde da Mel (plano Grátis ou Plus),
**quero** ver e registrar consultas, exames e remédios do meu pet em um só lugar,
**para que** eu não dependa da memória nem de papéis espalhados.

> Origem: HU03 do [PRD v2](../08-aucuidado-prd-v2.md) · RF08, RF09 (criar e editar), RF10 · RM10 (registros da clínica)
> Relacionadas: [US01](US01%20Cadastrar%20o%20pet%20com%20o%20essencial.md) (registros gerados no cadastro) · [US02](US02%20Alternar%20entre%20varios%20pets.md) (troca de pet) · US04 (vacina) · US05 (excluir e desfazer) · US19 (push)
> Grill-me: [US03 Ver o historico de saude.grillme.md](US03%20Ver%20o%20historico%20de%20saude.grillme.md) · Testes: [US03 Ver o historico de saude.teste.md](US03%20Ver%20o%20historico%20de%20saude.teste.md)

---

### 1. 💼 Contexto de Negócio (O Porquê)

Hoje o histórico de saúde do pet fica espalhado: carteirinha de papel, receitas na gaveta, laudos no e-mail, datas na memória. Na consulta, o tutor não lembra quando foi o último exame nem qual remédio o pet tomou. Para a Juliana, que tem rotina preventiva, isso gera insegurança. Para o Seu Valdi, que só vai ao veterinário em emergência, significa chegar sem nenhuma informação.

O prontuário do AuCuidado reúne consultas, exames, remédios e vacinas em ordem cronológica, com um resumo de saúde no topo. Ele também alimenta os lembretes e as orientações personalizadas. O registro de vacinas tem fluxo próprio (US04), e a exclusão com "Desfazer" é tratada na US05.

### 🎨 Protótipo

Não há Figma. O protótipo é o app navegável: 🔗 [AuCuidado, Design de app mobile](https://claude.ai/artifact/RJKiLKW8tDW8hac6xFnNFU), aba **Prontuário**, folha "Registrar" e telas de formulário e detalhe do registro.

*Sem prints nesta versão. Textos citados vêm do protótipo de 28/11, exceto os marcados como "novo".*

---

### 2. 🖥️ Fluxo de Funcionamento (O Quê)

*   **Acesso**: aba **Prontuário** (barra inferior).
*   **Perfil**: tutor, Grátis ou Plus. Pet somente leitura (US02, MVP) só permite consultar.
*   **Comportamento passo a passo**:
    *   *Passo 1*: O tutor abre a aba Prontuário. No topo, o **Resumo de saúde** do pet; abaixo, o bloco **Agendado** (se houver) e a lista de registros dos **últimos 12 meses**, agrupada por mês, do mais recente para o mais antigo.
    *   *Passo 2*: Os filtros **Todos, Vacinas, Consultas, Exames e Remédios** limitam a lista. No filtro Exames, a lista vira uma linha do tempo por ano, com "Exame anterior: [data]".
    *   *Passo 3*: No fim da lista, **"Ver anos anteriores"** carrega o histórico mais antigo.
    *   *Passo 4*: Ao tocar em um registro, abre o **detalhe**, com "Editar" (e "Excluir", tratado na US05).
    *   *Passo 5*: O botão **"Registrar"** abre a folha de tipos: Vacina e Foto da carteirinha (US04), Consulta, Exame e Remédio (esta história).
    *   *Passo 6*: O tutor preenche o formulário e toca em **"Salvar"**. O registro aparece no mês certo da lista, e o resumo e os lembretes são atualizados.
    *   *Passo 7*: Se sair do formulário sem salvar, o rascunho fica guardado. Ao voltar ao Prontuário, aparece *"Você tem um registro não salvo. Continuar?"* com "Continuar" e "Descartar".

```mermaid
flowchart TD
  A[Aba Prontuário] --> B[Resumo de saúde]
  A --> C[Lista: últimos 12 meses por mês]
  C -->|Filtro| C
  C -->|Ver anos anteriores| C2[Histórico antigo]
  C -->|Toca no registro| D[Detalhe]
  D -->|Editar| F
  A -->|Registrar| E{Tipo}
  E -->|Vacina ou foto| US04[US04]
  E -->|Consulta, Exame, Remédio| F[Formulário]
  F -->|Salvar válido| G[Registro na lista; resumo e lembretes atualizados]
  F -->|Erro| F
  F -->|Sai sem salvar| H[Rascunho guardado]
```

---

### 3. 📊 Campos e Dados Envolvidos (Os Dados)

**Resumo de saúde** (somente leitura, com "Atualizar dados de saúde", que abre o passo 6 do cadastro)
*   Condições de saúde, remédios em uso, última internação, última consulta, veterinário, alimentação, microchip, plano de saúde e situação das vacinas (tag "Em dia", "Vencendo" ou "Atrasadas").

**Consulta**
*   **Motivo** (texto, obrigatório). **Data** (obrigatória, não futura). **Local ou veterinário** (texto, opcional, com atalho "Usar [veterinário do pet]" e "Buscar veterinário cadastrado"). **Observações** (texto, opcional). **Retorno** (data, opcional, não pode ser antes da consulta; gera lembrete).

**Exame**
*   **Nome do exame** (texto, obrigatório). **Data** (obrigatória, não futura). **Local** (opcional). **Resultado** (texto livre, opcional). **Anexos** (opcional): PDF, PNG ou JPG, ou links. Protótipo: até 3 arquivos de até 1 MB. MVP: até 5 arquivos de até 10 MB.

**Remédio**
*   **Nome** (obrigatório). **Dose** (texto, obrigatória). **Frequência** (texto, obrigatória). **Início** (data, obrigatória). **Fim** (data, opcional; sem fim, é uso contínuo). **Observações** (opcional).

**Registro vindo de clínica parceira** *(MVP)*: os mesmos campos, com o selo "Enviado pela [clínica]".

---

### 4. 🛑 Regras de Negócio e Restrições (Os Limites)

*   **RN01**: A lista mostra os registros do pet selecionado dos últimos 12 meses, agrupados por mês, do mais recente para o mais antigo. "Ver anos anteriores" carrega o restante. Os filtros valem para todo o histórico.
*   **RN02**: O bloco "Agendado" mostra os agendamentos futuros do pet antes da lista.
*   **RN03**: O Resumo de saúde reflete o último dado de cada item. Um remédio fica em "em uso" do início até a data de fim; sem data de fim, fica até o tutor editar.
*   **RN04**: Campos obrigatórios por tipo conforme a seção 3. "Salvar" só grava com tudo válido.
*   **RN05**: A data de consulta, exame e início de remédio não pode ser futura. Para algo futuro, o app indica "Agendar".
*   **RN06**: O retorno não pode ser antes da consulta, e o fim do remédio não pode ser antes do início.
*   **RN07**: O retorno de consulta gera um lembrete na data do retorno.
*   **RN08**: Fim de remédio gera um lembrete na data de fim ("Fim do tratamento do [nome]: [remédio]"). No MVP, o tutor pode ativar o lembrete de cada dose por push (US19), e esse lembrete pode ser desligado.
*   **RN09**: Anexos de exame: PDF, PNG ou JPG, ou links. Protótipo: até 3 arquivos de 1 MB. MVP: até 5 arquivos de 10 MB.
*   **RN10**: O app nunca interpreta resultado de exame nem afirma doença. O detalhe do exame mostra *"Converse com o veterinário do [nome] sobre este resultado."*
*   **RN11**: Sair do formulário sem salvar guarda um rascunho, um por pet. Ao voltar ao Prontuário, o app oferece continuar ou descartar.
*   **RN12**: Registros gerados pelo cadastro (US01) podem ser editados como qualquer outro.
*   **RN13** *(MVP)*: Registros enviados por clínica parceira têm o selo "Enviado pela [clínica]". O tutor pode acrescentar observações e ocultá-los da lista, mas não pode alterar os dados nem excluí-los. Os ocultos aparecem no filtro "Mostrar ocultos", no fim dos filtros, cada um com "Reexibir".
*   **RN14**: Pet somente leitura (US02, MVP) não mostra "Registrar" nem "Editar".

---

### 5. 🚨 Cenários de Erro e Exceções

*   **Campo obrigatório vazio** (novo): *"Falta preencher [campo]."* no campo, e o botão não salva.
*   **Data futura** (novo, segue o padrão da vacina): *"Confira a data: a consulta não pode ter sido no futuro. Para marcar uma data futura, use Agendar."* (ou "o exame", "o início do remédio").
*   **Retorno antes da consulta** (novo): *"Confira o retorno: ele não pode ser antes da data da consulta."*
*   **Fim antes do início** (protótipo): *"Confira o fim: ele não pode ser antes do início."*
*   **Arquivo grande** (novo): *"Este arquivo tem mais de [1/10] MB. Envie um arquivo menor ou um link."*
*   **Formato inválido** (novo): *"Use PDF, PNG ou JPG."*
*   **Limite de anexos** (novo): *"Você já anexou [3/5] arquivos. Remova um para anexar outro."*
*   **Prontuário vazio**: *"Nenhum registro no prontuário do [nome] ainda."* Por filtro: *"Nenhuma consulta registrada para [o/a] [nome] ainda."* (varia por tipo).
*   **Registro da clínica** (MVP): ao tentar editar, *"Este registro foi enviado pela [clínica] e não pode ser alterado. Você pode acrescentar uma observação."*

---

### 🧪 6. Critérios de Aceite (BDD - Gherkin)

#### Cenário 1: Ver o histórico
*   **Dado** que a Mel tem 2 consultas, 1 exame e 1 remédio nos últimos 12 meses.
*   **Quando** a tutora abre a aba Prontuário.
*   **Então** vê o Resumo de saúde e os 4 registros agrupados por mês, do mais recente para o mais antigo.

#### Cenário 2: Registrar consulta com retorno
*   **Dado** que a tutora está no formulário de Consulta.
*   **Quando** preenche motivo, data de hoje e retorno em 30 dias e toca em "Salvar".
*   **Então** a consulta aparece no topo da lista, "Última consulta" no resumo passa a ser hoje e um lembrete de retorno é criado para daqui a 30 dias.

#### Cenário 3: Data futura bloqueada
*   **Dado** o formulário de Exame.
*   **Quando** a tutora escolhe a data de amanhã e toca em "Salvar".
*   **Então** vê *"Confira a data: o exame não pode ter sido no futuro. Para marcar uma data futura, use Agendar."* e nada é gravado.

#### Cenário 4: Anexo grande demais (protótipo)
*   **Dado** o formulário de Exame no protótipo.
*   **Quando** a tutora anexa um PDF de 3 MB.
*   **Então** vê *"Este arquivo tem mais de 1 MB. Envie um arquivo menor ou um link."* e o arquivo não é anexado.

#### Cenário 5: Remédio sai de "em uso"
*   **Dado** um remédio com fim ontem.
*   **Quando** a tutora abre o Prontuário.
*   **Então** o remédio não aparece em "Remédios em uso" no resumo, mas continua na lista de registros.

#### Cenário 6: Registro da clínica (MVP)
*   **Dado** uma consulta enviada pela Clínica Bem-Estar.
*   **Quando** a tutora abre o detalhe.
*   **Então** vê o selo "Enviado pela Clínica Bem-Estar", pode acrescentar uma observação e não vê "Editar" nem "Excluir".

---

## 📎 Arquivos que acompanham a história
- [US03 Ver o historico de saude.grillme.md](US03%20Ver%20o%20historico%20de%20saude.grillme.md)
- [US03 Ver o historico de saude.teste.md](US03%20Ver%20o%20historico%20de%20saude.teste.md)
