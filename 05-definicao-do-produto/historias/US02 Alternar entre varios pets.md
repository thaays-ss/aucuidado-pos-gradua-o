---
dependencies:["US02 Alternar entre varios pets.teste.md", "US02 Alternar entre varios pets.grillme.md"]
---

# 🚀 [Pets] Alternar entre vários pets

**Eu, como** tutor de mais de um pet (plano Plus no MVP; liberado no teste do protótipo),
**quero** alternar entre meus pets e arquivar os que não estão mais comigo,
**para que** eu cuide de cada um de acordo com o que ele precisa, sem misturar dados.

> Origem: HU02 do [PRD v2](../08-aucuidado-prd-v2.md) · RF06, RM08 · AJ01 · CA05 do PRD 06
> Depende de: [US01 Cadastrar o pet com o essencial](US01%20Cadastrar%20o%20pet%20com%20o%20essencial.md)
> Grill-me: [US02 Alternar entre varios pets.grillme.md](US02%20Alternar%20entre%20varios%20pets.grillme.md) · Testes: [US02 Alternar entre varios pets.teste.md](US02%20Alternar%20entre%20varios%20pets.teste.md)

---

### 1. 💼 Contexto de Negócio (O Porquê)

Muitos tutores têm mais de um animal, e cada um tem espécie, idade, saúde e ração diferentes. Se o app mistura os dados, a promessa "o AuCuidado conhece o seu pet" quebra. O tutor precisa trocar de pet em um toque, ver de quem são os lembretes e saber quais pets pedem atenção, sem perder o que estava fazendo.

A vida do pet também muda: ele pode falecer, ser doado ou mudar de lar. O app precisa tratar isso com cuidado, sem continuar enviando lembretes e ofertas sobre um animal que não está mais com o tutor.

No MVP, ter mais de um pet é um recurso do Plus. No teste do protótipo, tudo fica liberado.

### 🎨 Protótipo

Não há Figma. O protótipo é o app navegável: 🔗 [AuCuidado, Design de app mobile](https://claude.ai/artifact/RJKiLKW8tDW8hac6xFnNFU), elementos Seletor de pet no topo, folha "Seus pets", tela "Qual pet você quer acessar?" e sino de lembretes.

*Sem prints nesta versão. Arquivar, excluir, limite de pets e downgrade são novos e não existem no protótipo de 28/11.*

---

### 2. 🖥️ Fluxo de Funcionamento (O Quê)

*   **Acesso**: seletor de pet no topo de todas as abas (avatar e nome, "Trocar de pet…"). Arquivar e excluir ficam na aba **Pet › Gerenciar pet**.
*   **Perfil**: tutor. No MVP, o plano Grátis tem 1 pet ativo e o Plus, até 10. No teste, tudo liberado.
*   **Comportamento passo a passo**:
    *   *Passo 1*: O tutor toca no seletor de pet. Abre a folha **"Seus pets"**, com os pets ativos em ordem de cadastro. Cada pet mostra foto ou inicial, nome, espécie e o número de lembretes atrasados ou vencendo.
    *   *Passo 2*: Ao tocar em um pet, a folha fecha e o app continua **na mesma aba**, agora com os dados, lembretes e recomendações desse pet.
    *   *Passo 3*: No fim da folha, **"Adicionar outro pet"** abre o cadastro (US01). Se houver rascunho, aparece "Continuar o cadastro do [nome]".
    *   *Passo 4*: No sino de lembretes, o contador soma todos os pets. Ao tocar em um lembrete de outro pet, o app troca o pet selecionado e abre a ação do lembrete.
    *   *Passo 5*: Na aba Pet, **"Gerenciar pet"** oferece **"Arquivar"** e **"Excluir"**.
    *   *Passo 6*: Ao arquivar, o app pergunta o motivo (opcional): "Faleceu", "Foi doado ou mudou de lar" ou "Outro". O pet sai do seletor e vai para **"Pets arquivados"**, na aba Pet, de onde pode ser reativado.
    *   *Passo 7*: Ao excluir, o app pede confirmação e apaga o pet e todo o histórico dele.

```mermaid
flowchart TD
  A[Qualquer aba] -->|Toca no seletor| B[Folha Seus pets]
  B -->|Toca em um pet| C[Mesma aba, dados do pet escolhido]
  B -->|Adicionar outro pet| D{Limite de 10 atingido?}
  D -->|Não| E[Cadastro US01]
  D -->|Sim| F[Aviso de limite]
  G[Aba Pet] -->|Gerenciar pet| H{Arquivar ou excluir?}
  H -->|Arquivar| I[Motivo opcional] --> J[Pet vai para Pets arquivados]
  J -->|Reativar| C
  H -->|Excluir| K{Confirma?}
  K -->|Sim| L[Pet e histórico apagados]
  K -->|Não| G
```

---

### 3. 📊 Campos e Dados Envolvidos (Os Dados)

*   **Item do seletor** (somente leitura): foto ou inicial, nome, espécie e contador de lembretes atrasados ou vencendo.
*   **Pet selecionado** (guardado): o último pet usado, que volta selecionado ao abrir o app.
*   **Status do pet**: Ativo, Arquivado ou Somente leitura (MVP, após downgrade).
*   **Motivo do arquivamento** (escolha única, opcional): Faleceu, Foi doado ou mudou de lar, Outro.
*   **Data do arquivamento** (automática).

---

### 4. 🛑 Regras de Negócio e Restrições (Os Limites)

*   **RN01**: O seletor mostra só os pets ativos, em ordem de cadastro, cada um com o contador de lembretes atrasados ou vencendo.
*   **RN02**: Trocar de pet mantém a aba atual. Todos os dados exibidos (prontuário, lembretes, recomendações, recompras) passam a ser do pet escolhido.
*   **RN03**: Ao abrir o app, o pet selecionado é o último usado. Se ele tiver sido arquivado ou excluído, vale o primeiro pet ativo.
*   **RN04**: O contador do sino soma os lembretes atrasados ou vencendo de todos os pets ativos. Tocar em um lembrete de outro pet troca o pet selecionado.
*   **RN05**: Limite de **10 pets por tutor, contando ativos e arquivados**. No 11º, o app bloqueia o cadastro e explica como liberar espaço.
*   **RN06**: Se o tutor trocar de pet no meio de um formulário, o rascunho fica salvo no pet de origem. Ao voltar para ele, o app oferece continuar (comportamento já existente no Prontuário).
*   **RN07**: Arquivar tira o pet do seletor e do contador, para os lembretes e cancela as recompras ativas e os agendamentos futuros dele. O histórico é mantido. O pet fica em "Pets arquivados", na aba Pet, e pode ser reativado.
*   **RN08**: O motivo do arquivamento é opcional. Se for "Faleceu", o app mostra *"Sentimos muito pelo [nome]."* e nunca mais envia lembretes, ofertas ou notificações sobre ele.
*   **RN09**: Reativar devolve o pet ao seletor e recalcula os lembretes a partir do histórico.
*   **RN10**: Excluir apaga o pet e todo o histórico dele, depois de confirmação. A exclusão não pode ser desfeita.
*   **RN11** *(MVP)*: Mais de um pet ativo exige o Plus. No teste do protótipo, fica liberado, com selo "Plus" no "Adicionar outro pet".
*   **RN12** *(MVP)*: Se o tutor sair do Plus com mais de um pet ativo, ele escolhe 1 pet para ficar ativo. Os demais ficam **somente leitura**, com cadeado: dá para ver o histórico, mas não há lembretes, registros novos nem compras. Nada é apagado, e tudo volta ao assinar o Plus de novo.
*   **RN13**: O tutor não pode arquivar nem excluir o único pet ativo sem antes ver o aviso de que o app ficará sem pet ativo e voltará às Boas-vindas para um novo cadastro.

---

### 5. 🚨 Cenários de Erro e Exceções

*   **Limite atingido**: *"Você chegou ao limite de 10 pets, contando os arquivados. Para cadastrar outro, exclua um pet."*
*   **Excluir pet**: *"Excluir o [nome] e todo o histórico dele? Isso não pode ser desfeito."* com "Excluir" e "Voltar".
*   **Arquivar pet com recompra ou agendamento**: *"Ao arquivar [o/a] [nome], a recompra e os agendamentos [dele/dela] serão cancelados."* (mostra só o que existir) com "Arquivar" e "Voltar".
*   **Último pet ativo**: *"O [nome] é o seu único pet ativo. Depois de arquivar, você vai cadastrar um novo pet para continuar usando o app."*
*   **Pet somente leitura (MVP)**: ao tentar registrar ou comprar, *"[O/A] [nome] está só para consulta no plano Grátis. Assine o Plus para cuidar de todos os seus pets."* com "Conhecer o Plus".
*   **Arquivado por falecimento**: *"Sentimos muito pelo [nome]."*

---

### 🧪 6. Critérios de Aceite (BDD - Gherkin)

#### Cenário 1: Troca de pet mantém a aba
*   **Dado** que o tutor tem Thor e Mel e está na aba Prontuário do Thor.
*   **Quando** abre o seletor e toca em Mel.
*   **Então** continua na aba Prontuário, e todos os dados, lembretes e recomendações passam a ser da Mel.

#### Cenário 2: Lembrete de outro pet
*   **Dado** que o Thor está selecionado e a Mel tem uma vacina atrasada.
*   **Quando** o tutor abre o sino e toca no lembrete da Mel.
*   **Então** a Mel passa a ser o pet selecionado e a ação do lembrete abre.

#### Cenário 3: Limite de pets
*   **Dado** que o tutor tem 8 pets ativos e 2 arquivados.
*   **Quando** toca em "Adicionar outro pet".
*   **Então** vê *"Você chegou ao limite de 10 pets, contando os arquivados…"* e o cadastro não abre.

#### Cenário 4: Arquivar por falecimento
*   **Dado** que o tutor está em Gerenciar pet do Thor.
*   **Quando** toca em "Arquivar", escolhe "Faleceu" e confirma.
*   **Então** vê *"Sentimos muito pelo Thor."*, o Thor sai do seletor e do contador, a recompra dele é cancelada e nenhum lembrete ou oferta sobre ele aparece de novo.

#### Cenário 5: Reativar pet arquivado
*   **Dado** que a Mel está em "Pets arquivados".
*   **Quando** o tutor toca em "Reativar".
*   **Então** a Mel volta ao seletor e os lembretes dela são recalculados.

#### Cenário 6: Downgrade para o Grátis (MVP)
*   **Dado** que o tutor tem Thor e Mel e cancela o Plus.
*   **Quando** o plano muda para Grátis.
*   **Então** o app pede para escolher 1 pet ativo; o outro fica com cadeado, só para consulta, e nada é apagado.

---

## 📎 Arquivos que acompanham a história
- [US02 Alternar entre varios pets.grillme.md](US02%20Alternar%20entre%20varios%20pets.grillme.md)
- [US02 Alternar entre varios pets.teste.md](US02%20Alternar%20entre%20varios%20pets.teste.md)
