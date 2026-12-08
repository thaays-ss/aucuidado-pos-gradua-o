---
dependencies:["US05 Desfazer uma exclusao.teste.md", "US05 Desfazer uma exclusao.grillme.md"]
---

# 🚀 [Prontuário] Desfazer uma exclusão

**Eu, como** tutor (plano Grátis ou Plus),
**quero** desfazer a exclusão de um registro feita sem querer,
**para que** eu não perca dados de saúde do meu pet.

> Origem: HU10 do [PRD v2](../08-aucuidado-prd-v2.md) · RF09 · CA07 do PRD 06 · meta de segurança "0 erros sem recuperação"
> Relacionadas: [US03](US03%20Ver%20o%20historico%20de%20saude.md) · [US04](US04%20Registrar%20uma%20vacina.md) · [US02](US02%20Alternar%20entre%20varios%20pets.md) (excluir pet não tem desfazer)
> Grill-me: [US05 Desfazer uma exclusao.grillme.md](US05%20Desfazer%20uma%20exclusao.grillme.md) · Testes: [US05 Desfazer uma exclusao.teste.md](US05%20Desfazer%20uma%20exclusao.teste.md)

---

### 1. 💼 Contexto de Negócio (O Porquê)

O tutor usa o app em momentos curtos, muitas vezes com uma mão só. Um toque errado em "Excluir" pode apagar a vacina que ele precisa mostrar na campanha ou o exame que o veterinário pediu. A meta de segurança do teste é zero erros sem recuperação. Um "Desfazer" rápido resolve o engano sem atrapalhar quem quer excluir de verdade com uma confirmação extra a cada vez.

### 🎨 Protótipo

Não há Figma. 🔗 [AuCuidado, Design de app mobile](https://claude.ai/artifact/RJKiLKW8tDW8hac6xFnNFU), tela de **detalhe do registro** (Prontuário › registro › "Excluir") e toast com "Desfazer".

---

### 2. 🖥️ Fluxo de Funcionamento (O Quê)

*   **Acesso**: Prontuário › tocar no registro › **"Excluir"**.
*   **Perfil**: tutor. Não se aplica a registros enviados por clínica (US03, RN13) nem a pet somente leitura.
*   **Comportamento passo a passo**:
    *   *Passo 1*: No detalhe do registro, o tutor toca em "Excluir". Não há confirmação.
    *   *Passo 2*: O app volta ao Prontuário, o registro some da lista e aparece o toast *"[Vacina V10] excluída."* com **"Desfazer"**, por 5 segundos.
    *   *Passo 3*: Se o tutor tocar em "Desfazer" nesse tempo, o registro volta para o mesmo lugar, com os mesmos dados, anexos e lembretes.
    *   *Passo 4*: Depois de 5 segundos sem "Desfazer", a exclusão vale de vez.

```mermaid
flowchart TD
  A[Detalhe do registro] -->|Excluir| B[Registro some; toast com Desfazer por 5 s]
  B -->|Desfazer em até 5 s| C[Registro volta igual; lembretes recalculados]
  B -->|5 s sem ação| D[Exclusão definitiva]
```

---

### 3. 📊 Campos e Dados Envolvidos (Os Dados)

*   **Toast**: tipo e nome do registro (ex.: "Vacina V10"), botão "Desfazer", contagem de 5 s.
*   **Registro restaurado**: todos os campos originais, anexos, data de criação e vínculos (lembretes, agendamento encerrado).

---

### 4. 🛑 Regras de Negócio e Restrições (Os Limites)

*   **RN01**: Excluir registro (vacina, consulta, exame, remédio) não pede confirmação; a proteção é o "Desfazer".
*   **RN02**: O "Desfazer" fica disponível por 5 segundos e restaura o registro com os mesmos dados, anexos e posição na lista.
*   **RN03**: Ao excluir, os lembretes que dependiam do registro são recalculados; ao desfazer, voltam ao estado anterior.
*   **RN04**: O toast continua visível por 5 s mesmo se o tutor trocar de aba ou de pet; "Desfazer" restaura no pet de origem.
*   **RN05**: Só a última exclusão pode ser desfeita. Uma nova exclusão substitui o toast anterior, e a anterior vale de vez.
*   **RN06**: Excluir um registro que encerrou um agendamento (US04, RN06) não reabre o agendamento; desfazer mantém o agendamento como "Realizado".
*   **RN07**: Registros enviados por clínica parceira (MVP) e pets somente leitura não mostram "Excluir".
*   **RN08**: Excluir um pet inteiro (US02) não tem "Desfazer"; usa confirmação.
*   **RN09** *(MVP)*: A exclusão só é enviada ao servidor depois dos 5 s. Se o app fechar antes, a exclusão vale.

---

### 5. 🚨 Cenários de Erro e Exceções

*   **Toast**: *"[Tipo] [nome] excluída(o)."* com "Desfazer". Ex.: *"Consulta de rotina excluída."*
*   **Restaurado**: *"Registro restaurado."*
*   **Falha ao excluir (MVP, sem conexão)**: *"Não foi possível excluir agora. Confira sua conexão e tente de novo."* O registro continua na lista.

---

### 🧪 6. Critérios de Aceite (BDD - Gherkin)

#### Cenário 1: Desfazer em até 5 segundos
*   **Dado** uma vacina V10 do Thor no Prontuário.
*   **Quando** o tutor exclui a V10 e toca em "Desfazer" em até 5 segundos.
*   **Então** a V10 volta para o mesmo lugar, com os mesmos dados, e o lembrete da V10 volta a "Em dia".

#### Cenário 2: Exclusão definitiva
*   **Dado** o mesmo registro excluído.
*   **Quando** passam 5 segundos sem "Desfazer".
*   **Então** o toast some e o registro não aparece mais.

#### Cenário 3: Duas exclusões seguidas
*   **Dado** que o tutor excluiu um exame e, em seguida, uma consulta.
*   **Quando** toca em "Desfazer".
*   **Então** só a consulta volta; o exame fica excluído.

#### Cenário 4: Registro da clínica
*   **Dado** um registro enviado pela clínica (MVP).
*   **Então** o detalhe não mostra "Excluir".

---

## 📎 Arquivos que acompanham a história
- [US05 Desfazer uma exclusao.grillme.md](US05%20Desfazer%20uma%20exclusao.grillme.md)
- [US05 Desfazer uma exclusao.teste.md](US05%20Desfazer%20uma%20exclusao.teste.md)
