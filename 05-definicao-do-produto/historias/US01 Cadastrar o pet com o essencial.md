---
dependencies:["US01 Cadastrar o pet com o essencial.teste.md", "US01 Cadastrar o pet com o essencial.grillme.md"]
---

# 🚀 [Cadastro] Cadastrar o pet só com o essencial

**Eu, como** tutor com pouco tempo (plano Grátis ou Plus),
**quero** cadastrar meu pet só com o essencial e completar o resto depois,
**para que** eu comece a receber orientações certas para ele sem perder tempo.

> Origem: HU01 do [PRD v2](../08-aucuidado-prd-v2.md) · RF01, RF02, RF03, RF04 · ajustes AJ02 e AJ05 · CA01 e CA14
> Grill-me: [US01 Cadastrar o pet com o essencial.grillme.md](US01%20Cadastrar%20o%20pet%20com%20o%20essencial.grillme.md) · Testes: [US01 Cadastrar o pet com o essencial.teste.md](US01%20Cadastrar%20o%20pet%20com%20o%20essencial.teste.md)

---

### 1. 💼 Contexto de Negócio (O Porquê)

O tutor do AuCuidado tem a rotina corrida e usa o celular em momentos curtos. Tudo o que o app oferece (orientações, lembretes, recomendações) depende do perfil do pet. Se o cadastro for longo, o tutor desiste antes de ver valor. Se for curto demais, as orientações saem genéricas, que é justamente a dor que o produto quer resolver.

A solução é um cadastro de 8 passos em que só os 4 primeiros são obrigatórios (espécie, nome e sexo, raça, idade e peso). Os passos de saúde, alimentação e preferência de compra podem ficar para depois, e o app convida o tutor a completá-los. A meta do teste é concluir o caminho mínimo em até 2 minutos, sem ajuda.

### 🎨 Protótipo

Não há Figma. O protótipo é o app navegável: 🔗 [AuCuidado, Design de app mobile](https://claude.ai/artifact/RJKiLKW8tDW8hac6xFnNFU), telas Boas-vindas, Consentimento, Cadastro (passos 1 a 8) e Perfil pronto.

*Sem prints nesta versão (decisão da PM). Textos de tela citados abaixo vêm do protótipo de 28/11, exceto os marcados como "novo".*

---

### 2. 🖥️ Fluxo de Funcionamento (O Quê)

*   **Acesso**: primeiro acesso ao app (Boas-vindas › "Cadastrar meu pet") ou, para um pet adicional, Seletor de pet › "Adicionar outro pet" e Perfil pronto › "Cadastrar outro pet".
*   **Perfil**: tutor. No teste do protótipo, todos os recursos ficam liberados. No MVP, o segundo pet em diante exige o Plus (tratado na US02 e na US17).
*   **Comportamento passo a passo**:
    *   *Passo 1*: Nas Boas-vindas, o tutor toca em **"Cadastrar meu pet"**.
    *   *Passo 2*: Aparece o **Consentimento** ("Antes de começar…"). Em "Concordo e continuar", segue para o cadastro. Em "Agora não", o app explica que sem o perfil não dá para personalizar e volta às Boas-vindas.
    *   *Passo 3*: O tutor preenche os **passos obrigatórios** (barra "Passo X de 8"): 1. espécie, 2. nome e sexo, 3. raça, 4. idade e peso.
    *   *Passo 4*: Do **passo 5 em diante**, cada tela mostra **"Continuar"**, **"Pular"** (vai para o próximo passo) e **"Completar depois"** (novo: vai direto ao Perfil pronto).
    *   *Passo 5*: O app mostra **"Perfil do [nome] pronto!"**, com fase de vida e porte calculados e **3 primeiros cuidados**, cada um com "Por quê:".
    *   *Passo 6*: "Ir para o início" leva à aba Início.
    *   *Passo 7*: Se o tutor pulou algum passo, a aba Pet mostra o aviso **"Complete o perfil do [nome] para receber orientações melhores"**. Ao tocar, ele volta ao primeiro passo pulado com o que já tinha preenchido.

```mermaid
flowchart TD
  A[Boas-vindas] -->|Cadastrar meu pet| B[Consentimento]
  B -->|Agora não| A
  B -->|Concordo e continuar| C[1. Espécie]
  C --> D[2. Nome e sexo]
  D --> E[3. Raça]
  E --> F[4. Idade e peso]
  F --> G[5. Vacinas e identificação]
  G --> H[6. Histórico de saúde]
  H --> I[7. Alimentação]
  I --> J[8. Preferência de compra]
  J --> K[Perfil pronto e 3 primeiros cuidados]
  G -. Pular .-> H
  H -. Pular .-> I
  I -. Pular .-> J
  J -. Pular .-> K
  G -. Completar depois .-> K
  H -. Completar depois .-> K
  I -. Completar depois .-> K
  K --> L[Início]
  K -. passos pulados .-> M[Aba Pet: aviso Complete o perfil]
  M --> G
```

---

### 3. 📊 Campos e Dados Envolvidos (Os Dados)

**Obrigatórios (passos 1 a 4)**
*   **Espécie** (escolha única): Cachorro, Gato, Ave, Peixe, Outros. Em "Outros", campo **"Qual é o animal?"** (texto, obrigatório).
*   **Nome** (texto, obrigatório, 1 a 30 caracteres).
*   **Sexo** (escolha única, obrigatório): Macho ou Fêmea. Usado na concordância dos textos ("o Thor", "a Mel").
*   **Raça**: para cão e gato, lista com busca e sinônimos, mais "Sem raça definida (SRD)" e "Outra raça" (com texto); obrigatória. Para ave, peixe e outros, opcional, com a opção "Não sei".
*   **Idade**: anos (0 a 30) e meses (0 a 11), com pelo menos 1 mês no total.
*   **Peso** (número com vírgula): cão de 0,5 a 90 kg; gato de 0,3 a 15 kg; demais de 0,01 a 200 kg.

**Opcionais (passos 5 a 8)**
*   **5. Vacinas e identificação**: tem carteirinha (Sim/Não), vacinas em dia (Sim/Não/Não sei), última vacina e data, microchip (15 números), castrado (Sim/Não/Não sei).
*   **6. Histórico de saúde**: condições (6 opções e "Outra"), remédios (nome, dose, frequência), internação (data e motivo), veterinário e clínica.
*   **7. Alimentação**: Ração, Alimentação natural, Mista ou Informar depois. Para ração ou mista: ração (catálogo compatível ou "Outra"), tamanho do pacote (0,1 a 50 kg), gramas por dia (opcional) e data da última compra.
*   **8. Preferência de compra**: Economia, Equilíbrio ou Qualidade.

**Calculados (somente leitura)**
*   **Fase de vida** (Filhote, Adulto, Idoso) e **Porte** (só cães: Pequeno, Médio, Grande), conforme RN07.

---

### 4. 🛑 Regras de Negócio e Restrições (Os Limites)

*   **RN01**: O cadastro só começa depois do consentimento. "Agora não" não salva nada e volta às Boas-vindas.
*   **RN02**: Os passos 1 a 4 são obrigatórios; "Continuar" só avança com os campos válidos.
*   **RN03**: Nos passos 5 a 8, "Pular" leva ao próximo passo e "Completar depois" leva direto ao Perfil pronto. O que já foi preenchido no passo atual é salvo.
*   **RN04**: A raça é obrigatória só para cão e gato. Para ave, peixe e outros, o tutor pode escolher "Não sei" ou seguir sem preencher.
*   **RN05**: Validações do cadastro conforme RN03 do PRD v2 (nome, idade, peso por espécie, microchip de 15 números, datas não futuras, pacote de 0,1 a 50 kg).
*   **RN06**: O cadastro é salvo como rascunho a cada passo. Ao voltar ao app, as Boas-vindas mostram "Continuar o cadastro do [nome]" e "Começar de novo". O rascunho não expira.
*   **RN07**: Fase de vida e porte são calculados ao concluir o passo 4, conforme RN01 e RN02 do PRD v2.
*   **RN08**: O Perfil pronto mostra 3 primeiros cuidados, cada um com o motivo. Se o tutor pulou o passo 5 ou 6, um dos três é um convite a completar (ex.: "Registre as vacinas do [nome]"), que abre o passo pulado.
*   **RN09**: Se o tutor pulou algum passo, a aba Pet mostra o aviso "Complete o perfil do [nome]…". O aviso some quando os passos 5 a 8 forem respondidos ("Informar depois", no passo 7, não conta como resposta). "Agora não" esconde o aviso por 7 dias.
*   **RN10**: Nome de pet não é único. Se já existir um pet do tutor com o mesmo nome, o app avisa e deixa continuar.
*   **RN11**: "Começar de novo" pede confirmação antes de apagar o rascunho.
*   **RN12**: "Voltar" entre os passos mantém tudo o que foi preenchido. Se o tutor trocar a espécie, o app limpa raça, peso e vacinas, que dependem dela, e avisa antes.
*   **RN13**: Os textos seguem o manual de voz e tom: o pet é chamado pelo nome, o tutor é tratado por "você", no máximo um "!" por tela e números no padrão brasileiro.

---

### 5. 🚨 Cenários de Erro e Exceções

*   **Espécie não escolhida**: *"Escolha o tipo de pet para continuar."*
*   **"Outros" sem o animal**: *"Falta dizer qual é o animal."*
*   **Nome vazio ou longo**: *"Falta o nome do pet."* / *"O nome precisa ter até 30 caracteres."*
*   **Sexo não escolhido**: *"Falta escolher macho ou fêmea."*
*   **Raça (cão e gato)**: *"Falta escolher a raça."* / *"Falta escrever a raça."* Sem resultado na busca: *"Não achamos essa raça na lista…"*, com a opção "Outra raça".
*   **Idade**: *"Confira os anos: use um número de 0 a 30."* / *"Confira os meses: use um número de 0 a 11."* / *"Informe pelo menos 1 mês de idade."*
*   **Peso fora da faixa (cão ou gato)**: *"Confira o peso: [N] kg está acima do esperado para um cão. Use vírgula para decimais, ex.: 12,5."* (ou "abaixo", ou "um gato").
*   **Peso fora da faixa (demais)**: *"Confira o peso: use um valor entre 0,01 e 200 kg."*
*   **Microchip**: *"Confira o microchip: use só números."* / *"Confira o microchip: ele tem 15 números e você digitou [N]."*
*   **Nome repetido** (novo): *"Você já tem um pet chamado [nome]. Quer continuar mesmo assim?"* com "Continuar" e "Trocar o nome".
*   **Começar de novo** (novo): *"Apagar o cadastro do [nome] e começar de novo?"* com "Apagar e começar" e "Voltar".
*   **Troca de espécie** (novo): *"Ao trocar a espécie, a raça, o peso e as vacinas que você informou serão apagados. Trocar mesmo assim?"*
*   **Recusa do consentimento**: *"Sem o perfil do pet, não conseguimos personalizar as orientações…"* e volta às Boas-vindas.

---

### 🧪 6. Critérios de Aceite (BDD - Gherkin)

#### Cenário 1: Caminho mínimo concluído
*   **Dado** que o tutor aceitou o consentimento e está no passo 1.
*   **Quando** preenche espécie, nome e sexo, raça, idade e peso válidos e toca em "Completar depois" no passo 5.
*   **Então** o app mostra *"Perfil do [nome] pronto!"*, com fase de vida, porte (se cão) e 3 primeiros cuidados que citam o nome e o motivo, e um deles convida a registrar as vacinas.

#### Cenário 2: Peso fora da faixa
*   **Dado** que o tutor escolheu "Cachorro" e está no passo 4.
*   **Quando** digita 250 no peso e toca em "Continuar".
*   **Então** o campo mostra *"Confira o peso: 250 kg está acima do esperado para um cão. Use vírgula para decimais, ex.: 12,5."* e o app não avança.

#### Cenário 3: Rascunho recuperado
*   **Dado** que o tutor preencheu até o passo 3 e fechou o app.
*   **Quando** abre o app de novo.
*   **Então** vê *"Continuar o cadastro do [nome]"* e, ao tocar, volta ao passo 3 com os dados preenchidos.

#### Cenário 4: Completar o perfil depois
*   **Dado** que o tutor pulou os passos 5 a 8.
*   **Quando** abre a aba Pet.
*   **Então** vê *"Complete o perfil do [nome] para receber orientações melhores"* e, ao tocar, abre o passo 5 com o que já tinha preenchido.

#### Cenário 5: Raça opcional para peixe
*   **Dado** que o tutor escolheu "Peixe".
*   **Quando** chega ao passo 3 e toca em "Continuar" sem escolher raça.
*   **Então** o app avança para o passo 4, sem erro.

#### Cenário 6: Recusa do consentimento
*   **Dado** que o tutor está na tela de consentimento.
*   **Quando** toca em "Agora não".
*   **Então** o app mostra a explicação, volta às Boas-vindas e não salva nenhum dado.

---

## 📎 Arquivos que acompanham a história
- [US01 Cadastrar o pet com o essencial.grillme.md](US01%20Cadastrar%20o%20pet%20com%20o%20essencial.grillme.md)
- [US01 Cadastrar o pet com o essencial.teste.md](US01%20Cadastrar%20o%20pet%20com%20o%20essencial.teste.md)
