> Projeto G2 · Personalização do relacionamento entre pet shops e tutores · Produto: **AuCuidado**

# AuCuidado: PRD do protótipo navegável

**Autor / Responsável:** Barbara Nascimento, Alice Rezende, Camila Ribeiro e Thays Soares
**Data:** 07/11/2026
**Versão:** 0.1 (protótipo para Lovable)
**Status:** Rascunho validado pelo grupo em entrevista guiada
**Base:** [04-aucuidado-one-pager.md](04-aucuidado-one-pager.md) · [05-aucuidado-metas-de-usabilidade.md](05-aucuidado-metas-de-usabilidade.md) · [01-definicao-e-nao-e.md](01-definicao-e-nao-e.md) · [03-mapa-do-produto.md](03-mapa-do-produto.md) · [../03-persona-e-jornada/](../03-persona-e-jornada/) · [../06-identidade-visual/](../06-identidade-visual/)

**Legenda:** **[Confirmado]** decisão do grupo · **[Relato]** vem da pesquisa qualitativa · **[Hipótese]** premissa assumida, a validar · **[Pendente]** em aberto

---

## 1. Visão geral

| | |
|---|---|
| **Produto** | AuCuidado, app mobile para tutores de cães e gatos |
| **Problema** | Tutores recebem orientações, ofertas e recomendações genéricas, que ignoram espécie, raça, idade e saúde do pet. Com a rotina corrida, os dados de saúde ficam espalhados e a ração acaba antes do esperado. |
| **Objetivo desta versão** | Ter um **protótipo navegável** (sem backend) para apresentar a proposta e testar as metas de usabilidade com tutores e com personas sintéticas. **[Confirmado]** |
| **Promessa** | "O AuCuidado conhece o seu pet." Cada orientação, lembrete e recomendação parte do perfil daquele animal. |

## 2. Contexto e evidências

| Fonte | O que diz | Tipo | Confiança |
|---|---|---|---|
| Pesquisa qualitativa, 30/10/2026, 3 tutores | 2 de 3 não lembram de nenhuma marca que tenha mostrado conhecer o pet | Relato | Baixa (amostra pequena) |
| Mesma pesquisa | 2 de 3 nunca receberam sugestão adequada à fase de vida ou à saúde do pet | Relato | Baixa |
| Mesma pesquisa | 1 recebeu recomendação fora de contexto (cirurgia cardíaca quando havia alternativas) | Relato | Baixa |
| Mesma pesquisa | Os 3 cadastrariam dados do pet em troca de recomendações e acharam útil a recompra automática | Relato | Baixa |
| Jornadas (Valdi e Juliana) | O momento crítico das duas jornadas é a **Evasão**: o produto acaba antes do esperado | Síntese do grupo | Média |

O problema ainda precisa ser validado em escala. O protótipo serve para isso.

## 3. Público e personas

Um único ator no protótipo: o **tutor**. Veterinário e parceiros (lojas, clínicas) existem só como dados simulados. **[Confirmado]**

| | **Seu Valdi** (pet é bicho) | **Juliana** (pet é filho) |
|---|---|---|
| Perfil | 52 anos, mecânico, casa com quintal na periferia | 34 anos, analista de marketing, apartamento em SP |
| Pet | Thor, vira-lata, 7 anos | Mel, golden retriever, 4 anos |
| Motivação de compra | Preço | Segurança e confiança |
| Relação com saúde | Só em emergência; vacina em campanha | Rotina preventiva, veterinário de confiança |
| Maior medo | Gastar demais | O pet adoecer sem ela perceber |
| O que o app precisa mostrar | Preço e preço por kg, prevenção como economia, linguagem simples | Organização, histórico completo, recomendações com motivo |

**Situação de uso:** celular, em momentos curtos (intervalo do trabalho, fila, sofá à noite). Uma tarefa por vez.

## 4. Proposta de valor

- **Benefício:** cuidar do pet de acordo com o que ele precisa, sem procurar informação em vários lugares.
- **Diferencial a validar [Hipótese]:** a mesma recompra antecipada resolve as duas pontas com argumentos diferentes, economia para o Valdi e tranquilidade para a Juliana. No protótipo, isso aparece como uma **preferência de compra** (Economia · Equilíbrio · Qualidade) que muda a ordem das ofertas e o texto do argumento.

## 5. Objetivos e métricas do teste de protótipo

Ligadas às metas de usabilidade (Nielsen). As metas numéricas são **[Hipótese]** do grupo e servem de referência para o teste.

| Meta | Indicador no teste | Alvo |
|---|---|---|
| Facilidade de aprendizagem | Tempo para concluir o cadastro do primeiro pet sem ajuda | ≤ 2 min |
| Eficiência | Toques para registrar uma vacina a partir da home | ≤ 5 toques |
| Eficiência | Toques para confirmar uma recompra a partir do aviso | ≤ 2 toques |
| Memorização | Taxa de sucesso ao repetir uma tarefa (ex.: achar a última vacina) depois de outra tarefa | ≥ 90% |
| Segurança | Erros sem recuperação (dado perdido, compra indesejada) | 0 |
| Satisfação | SUS ao fim da sessão | ≥ 68 |
| Hipótese de negócio | % de participantes que ativam a recompra quando ela é oferecida | Registrar (sem alvo) |
| Hipótese de negócio | Percepção de economia de tempo (escala 1–5) | Registrar (sem alvo) |

## 6. Escopo do MVP (protótipo)

### Incluído **[Confirmado]**
1. **Onboarding guiado** com cadastro mínimo do pet e primeiras orientações.
2. **Vários pets por tutor**, com seletor no topo e "Adicionar outro pet".
3. **Perfil inteligente do pet:** fase de vida, porte, condições de saúde e orientações com o motivo explicado.
4. **Prontuário:** vacinas, consultas, exames e remédios. Dá para criar, editar, excluir, desfazer e ver em ordem cronológica.
5. **Lembretes** de vacina, remédio, consulta e ração, com ação em um toque.
6. **Recomendações e recompra em marketplace:** ofertas de lojas fictícias com preço, preço por kg e prazo; aviso antes de cada recompra; confirmar, adiar, alterar ou cancelar.
7. **Agendamento simulado:** clínicas fictícias, data, horário e confirmação.

### Hipóteses de implementação **[Hipótese, autorizadas pelo grupo]**
- Dados salvos no navegador (localStorage). Nada se perde ao recarregar a página nem ao sair no meio de um cadastro.
- Histórico simulado gerado depois do cadastro, coerente com espécie, idade e peso.
- Pagamento simulado (cartão fictício já salvo).
- Notificações só dentro do app (banner e central de lembretes).
- Tela "Sobre esta demo" com "Recomeçar demo" e "Simular aviso de recompra", para conduzir o teste.

### Fora do escopo **[Confirmado]**
Login e cadastro do tutor com senha, banco de dados, pagamento real, integração com lojas, clínicas ou laboratórios reais, push real, upload de exames em PDF ou foto, plano de saúde, hotel e passeador, programa de fidelidade, telemedicina, perfil do veterinário, painel de parceiros, modo escuro e espécies além de cão e gato.

### Futuro (roadmap)
Autenticação e LGPD completa (exportar e excluir dados), integração real com marketplace e clínicas, lembretes push, portal do veterinário, upload de documentos, campanhas de vacinação do bairro e fidelidade.

**Por que esse corte:** as três features do one-pager mais o agendamento cobrem as fases das duas jornadas (Entrada: orientação confiável; Engajamento: prontuário e agendamento; Evasão: recompra). O resto não muda o que o teste precisa responder.

## 7. Jornadas e fluxos

### 7.1 Primeiro acesso e cadastro do pet

```mermaid
flowchart TD
  A[Boas-vindas] --> B[Consentimento de uso dos dados do pet]
  B -->|Aceita| C[Passo 1: espécie]
  B -->|Não aceita| B2[Explica que o app precisa do perfil para personalizar] --> B
  C --> D[Passo 2: nome e sexo]
  D --> E[Passo 3: raça ou SRD]
  E --> F[Passo 4: idade e peso]
  F --> G{Dados válidos?}
  G -->|Não| G2[Mensagem que diz o que corrigir] --> F
  G -->|Sim| H[Passo 5 opcional: preferência de compra]
  H --> I[Perfil pronto e primeiras orientações]
  I --> J[Gera histórico simulado e lembretes]
  J --> K[Início]
```

Se o tutor sair no meio, o rascunho fica salvo e, ao voltar, o app pergunta: "Continuar o cadastro do Thor?"

### 7.2 Recompra

```mermaid
flowchart TD
  A[Lembrete: ração acaba em cerca de X dias] --> B[Ver ofertas]
  B --> C[Comparar lojas: preço, preço por kg, prazo]
  C --> D[Escolher oferta]
  D --> E{Ativar recompra automática?}
  E -->|Não| F[Comprar só desta vez] --> G[Pedido confirmado]
  E -->|Sim| H[Configurar: quantidade e frequência sugerida]
  H --> G
  G --> I[Próximo aviso 3 dias antes da cobrança]
  I --> J{Tutor decide}
  J -->|Confirmar| G
  J -->|Adiar| K[Escolhe 3, 7 ou 14 dias] --> I
  J -->|Alterar| C
  J -->|Cancelar| L[Confirma cancelamento] --> M[Recompra desativada, pode reativar]
  J -->|Não responde| N[Pedido segue na data avisada] --> G
```

### 7.3 Agendamento

```mermaid
flowchart TD
  A[Lembrete de vacina ou consulta] --> B[Agendar]
  B --> C[Lista de clínicas fictícias]
  C --> D[Escolher data e horário]
  D --> E{Horário disponível?}
  E -->|Não| F[Mostra próximos horários livres] --> D
  E -->|Sim| G[Revisar e confirmar]
  G --> H[Agendado: aparece no prontuário e nos lembretes]
  H --> I{Precisa mudar?}
  I -->|Reagendar| D
  I -->|Cancelar| J[Confirma e volta a ser pendente]
```

## 8. Telas e navegação

**Navegação inferior fixa com 4 abas [Hipótese]:** Início · Prontuário · Compras · Pet. No topo de todas as abas ficam o **seletor de pet** (avatar e nome, que abre a lista de pets e o "Adicionar outro pet") e o ícone de **lembretes**, com contador.

| ID | Tela | Finalidade | Ação principal | Estados relevantes |
|---|---|---|---|---|
| T01 | Boas-vindas | Apresentar a promessa | "Cadastrar meu pet" | Rascunho existente: "Continuar o cadastro do Thor" |
| T02 | Consentimento | Explicar o uso dos dados do pet (LGPD) | "Concordo e continuar" | Recusa: explicação e volta |
| T03 | Onboarding (5 passos) | Cadastro mínimo | "Continuar" | Barra "Passo X de 5", validação por campo |
| T04 | Perfil pronto | Mostrar valor imediato | "Ir para o início" | Celebração ("Perfil do Thor pronto!") e 3 primeiras orientações |
| T05 | Início | Resumo do dia do pet | Ação do lembrete mais próximo | Sem lembretes: "Tudo em dia com o Thor" |
| T06 | Prontuário | Histórico cronológico | "Registrar" | Filtros por tipo; vazio por tipo |
| T07 | Registrar ou editar registro | Criar ou editar vacina, consulta, exame ou remédio | "Salvar" | Erro por campo; rascunho salvo |
| T08 | Detalhe do registro | Ver, editar, excluir | "Editar" | Excluir com "Desfazer" por 5 s |
| T09 | Compras | Recompras ativas e recomendações | "Ver ofertas" / "Recomprar" | Sem recompra ativa: convite para ativar |
| T10 | Ofertas do produto | Comparar lojas | "Escolher" | Ordenação; loja sem estoque |
| T11 | Configurar recompra | Quantidade, frequência, loja, pagamento | "Ativar recompra" | Resumo do valor e da data |
| T12 | Aviso de recompra | Decidir antes da cobrança | "Confirmar recompra" | Adiar, Alterar, Cancelar |
| T13 | Agendar | Clínica, data, horário, confirmação | "Confirmar agendamento" | Sem horário; sucesso |
| T14 | Perfil do pet | Dados, condições, orientações, editar | "Editar perfil" | Sem condições: "Nenhuma condição registrada" |
| T15 | Lembretes | Todos os lembretes do pet ou de todos os pets | Ação de cada lembrete | Agrupados por Atrasado, Vencendo, Em dia |
| T16 | Sobre esta demo | Conduzir o teste | "Recomeçar demo" | Aviso de que os dados são fictícios |

## 9. Requisitos funcionais

| ID | Requisito | Prioridade | Meta / dor ligada | Depende de |
|---|---|---|---|---|
| RF01 | Onboarding em até 5 passos, pedindo só espécie, nome (com sexo, para concordar "o Thor" / "a Mel"), raça, idade e peso; a preferência de compra é opcional | Alta | Aprendizagem | — |
| RF02 | Salvar rascunho do cadastro e de registros automaticamente e oferecer continuar | Alta | Segurança | RF01 |
| RF03 | Calcular fase de vida e porte a partir do perfil (regras na seção 12) | Alta | Personalização | RF01 |
| RF04 | Mostrar 3 orientações personalizadas logo depois do cadastro, cada uma com o motivo | Alta | Aprendizagem, Satisfação | RF03 |
| RF05 | Gerar histórico simulado (vacinas, 1 consulta, ração atual) coerente com o perfil | Alta | Demo | RF03 |
| RF06 | Cadastrar vários pets e alternar pelo seletor do topo, que mantém a aba atual | Alta | Confirmado | RF01 |
| RF07 | Home com: card do pet, lembrete mais urgente, atalhos visíveis "Registrar vacina", "Minha recompra" e "Agendar", e orientação do dia | Alta | Eficiência, Memorização | RF05 |
| RF08 | Prontuário com 4 tipos, ordem cronológica (mais recente primeiro) e filtros | Alta | Organização | RF05 |
| RF09 | Criar, editar e excluir registros, com "Desfazer" por 5 s depois de excluir | Alta | Segurança | RF08 |
| RF10 | Validar datas, peso e campos obrigatórios antes de salvar, com mensagem que diz como corrigir | Alta | Segurança | — |
| RF11 | Lembretes com estado (Em dia, Vencendo, Atrasado) em ícone e palavra, e ação de um toque | Alta | Eficiência | RF05 |
| RF12 | Recomendações de produtos filtradas pelo perfil, cada uma com "Por que para o Thor" | Alta | Satisfação | RF03 |
| RF13 | Ofertas de 3 lojas fictícias por produto, com preço, preço por kg, frete e prazo; ordenação segue a preferência de compra | Alta | Valdi e Juliana | RF12 |
| RF14 | Prever quando a ração acaba e avisar com 7 dias de antecedência | Alta | Evasão | RF05 |
| RF15 | Ativar recompra com resumo de produto, quantidade, loja, valor, data e pagamento simulado | Alta | Segurança | RF13 |
| RF16 | Aviso 3 dias antes de cada recompra, com Confirmar, Adiar (3, 7 ou 14 dias), Alterar e Cancelar | Alta | Segurança, controle | RF15 |
| RF17 | Agendamento simulado: clínica, data (próximos 14 dias), horário, confirmação, reagendar e cancelar | Média | Confirmado | RF11 |
| RF18 | Perfil do pet editável, com condições de saúde e castração; editar o perfil recalcula orientações e recomendações | Média | Personalização | RF03 |
| RF19 | Central de lembretes agrupada por estado, filtrável por pet | Média | Eficiência | RF11 |
| RF20 | Tela "Sobre esta demo" com "Recomeçar demo" e "Simular aviso de recompra" | Média | Condução do teste | — |
| RF21 | Banner de notificação dentro do app quando houver aviso de recompra ou lembrete atrasado (no máximo 1 por sessão) | Baixa | "Não encher de notificação" | RF11, RF16 |

## 10. Histórias de usuário

- **HU01:** Como tutor com pouco tempo, quero cadastrar meu pet em poucos passos, para receber orientações certas para ele sem perder tempo.
- **HU02:** Como tutor de mais de um pet, quero alternar entre eles, para cuidar de cada um de acordo com o que ele precisa.
- **HU03:** Como Juliana, quero ver todo o histórico de saúde da Mel em um só lugar, para não depender da memória nem de papéis espalhados.
- **HU04:** Como tutor, quero registrar uma vacina em poucos toques, para manter o prontuário atualizado.
- **HU05:** Como Seu Valdi, quero comparar o preço por kg da ração em lojas diferentes, para gastar menos sem trocar de ração toda hora.
- **HU06:** Como tutor, quero ser avisado antes de a ração acabar, para não ser pego de surpresa.
- **HU07:** Como tutor, quero confirmar, adiar, alterar ou cancelar uma recompra antes da cobrança, para ter controle sobre o que gasto.
- **HU08:** Como tutor, quero saber por que um produto foi recomendado, para confiar na sugestão.
- **HU09:** Como Juliana, quero agendar a vacina atrasada direto do lembrete, para resolver na hora.
- **HU10:** Como tutor, quero desfazer uma exclusão feita sem querer, para não perder dados do meu pet.

## 11. Critérios de aceite

**CA01 – Cadastro mínimo (HU01)**
Dado que o tutor está no onboarding,
quando preenche espécie, nome e sexo, raça, idade e peso válidos e toca em "Continuar",
então o app mostra "Perfil do [nome] pronto!" com 3 orientações que citam o nome, a fase de vida e o motivo de cada uma.

**CA02 – Rascunho (HU01)**
Dado que o tutor preencheu o passo 3 e recarregou a página,
quando abre o app,
então vê "Continuar o cadastro do [nome]" e volta ao passo 3 com os dados preenchidos.

**CA03 – Validação de peso**
Dado um cão,
quando o tutor digita 250 no peso,
então o campo mostra erro com o texto "Confira o peso: 250 kg está acima do esperado para um cão. Use vírgula para decimais, ex.: 12,5." e o botão não avança.

**CA04 – Data no futuro**
Dado o registro de uma vacina aplicada,
quando a data de aplicação é posterior a hoje,
então aparece "Confira a data: a vacina não pode ter sido aplicada no futuro. Para marcar uma data futura, use Agendar."

**CA05 – Vários pets (HU02)**
Dado que existem Thor e Mel,
quando o tutor troca de pet no seletor estando na aba Prontuário,
então continua na aba Prontuário, e todos os dados, lembretes e recomendações passam a ser da Mel.

**CA06 – Registrar vacina (HU04)**
Dado que o tutor está na home,
quando toca em "Registrar vacina", escolhe a vacina, a data e salva,
então o registro aparece no topo do prontuário, o lembrete daquela vacina passa a "Em dia · próxima em MM/AAAA" e o fluxo tem no máximo 5 toques.

**CA07 – Desfazer (HU10)**
Dado um registro excluído,
quando o tutor toca em "Desfazer" em até 5 segundos,
então o registro volta para o mesmo lugar, com os mesmos dados.

**CA08 – Comparar lojas (HU05)**
Dado o produto atual do pet,
quando o tutor abre "Ver ofertas",
então vê 3 lojas com preço, preço por kg (R$ 0,00/kg), frete e prazo, e a ordem segue a preferência de compra (Economia: menor preço por kg primeiro).

**CA09 – Aviso antes da recompra (HU06, HU07)**
Dado uma recompra ativa,
quando faltam 3 dias para a data do pedido (ou o tutor usa "Simular aviso de recompra"),
então aparece o aviso com produto, quantidade, loja, valor total e data, e quatro ações: Confirmar, Adiar, Alterar, Cancelar.

**CA10 – Cancelar recompra**
Dado o aviso de recompra,
quando o tutor toca em "Cancelar recompra",
então o app pede confirmação ("Cancelar a recompra da ração do Thor? Você pode ativar de novo quando quiser.") e, se ele confirmar, a recompra fica como "Desativada" e a ação "Ativar de novo" aparece.

**CA11 – Motivo da recomendação (HU08)**
Dado qualquer produto recomendado,
então o card mostra uma linha "Por que para o [nome]" baseada em espécie, porte, fase de vida ou condição de saúde.

**CA12 – Agendar (HU09)**
Dado um lembrete "Atrasada há X dias",
quando o tutor toca em "Agendar", escolhe clínica, data e horário e confirma,
então vê "Agendado: [vacina] do [nome] em DD/MM às HHhMM, na [clínica]", e o lembrete passa a "Agendada para DD/MM".

**CA13 – Nunca diagnosticar**
Dado qualquer texto de orientação ou lembrete,
então ele não afirma doença nem indica tratamento, e em sinais de risco orienta procurar um veterinário.

## 12. Regras de negócio

Todos os valores de saúde e consumo são **ilustrativos [Pendente: validação veterinária]**.

**RN01 – Fase de vida**
- Cão: Filhote < 12 meses (raças grandes < 18 meses) · Adulto até 6 anos · Idoso ≥ 7 anos.
- Gato: Filhote < 12 meses · Adulto até 9 anos · Idoso ≥ 10 anos.

**RN02 – Porte (cães, pelo peso)**
Pequeno < 10 kg · Médio 10 a 25 kg · Grande > 25 kg. Gatos não têm porte.

**RN03 – Validação do cadastro**
- Nome: obrigatório, 1 a 30 caracteres. Sexo (macho ou fêmea): obrigatório, usado só para a concordância dos textos.
- Idade: anos (0 a 30) e meses (0 a 11); pelo menos um maior que zero.
- Peso: com vírgula decimal. Cão de 0,5 a 90 kg; gato de 0,3 a 15 kg.
- Raça: lista por espécie, com busca, mais "Sem raça definida (SRD)".

**RN04 – Vacinas do histórico simulado**
- Cão: V10 e Antirrábica, com reforço anual; filhote faz 3 doses de V10 com 21 dias entre elas.
- Gato: V4 e Antirrábica, anuais.
- Para o protótipo mostrar estados diferentes, o histórico gerado tem pelo menos 1 lembrete "Em dia" e 1 "Vencendo" ou "Atrasado".

**RN05 – Previsão de ração**
- Consumo diário ilustrativo, em gramas: cão adulto = peso × 15; cão filhote = peso × 25; cão idoso = peso × 12; gato = peso × 12 (filhote × 20).
- Dias restantes = (gramas restantes do pacote) ÷ consumo diário. O histórico simulado começa com o pacote entre 60% e 80% usado.
- "Vencendo" quando faltam ≤ 7 dias; "Atrasado" quando já acabou.

**RN06 – Recompra**
- A data do pedido = data em que a ração acaba − prazo de entrega da loja − 2 dias de folga.
- O aviso aparece 3 dias antes da data do pedido.
- Se não houver resposta, o pedido segue na data avisada (simulado).
- Adiar move a data em 3, 7 ou 14 dias. Alterar permite trocar produto, quantidade ou loja.
- Cancelar sempre pede confirmação e é reversível ("Ativar de novo").
- Valor exibido = preço × quantidade + frete, no formato R$ 0,00.

**RN07 – Recomendações**
- Só aparecem produtos compatíveis com espécie, porte e fase de vida.
- Uma condição de saúde marcada (ex.: "Pele sensível", "Sobrepeso", "Problema renal") prioriza produtos marcados para ela e nunca recomenda procedimento médico.
- Cada recomendação traz um motivo de uma frase.
- Preferência de compra: **Economia** ordena por menor preço por kg e destaca economia ("Economiza R$ 12,40 por mês"); **Qualidade** ordena por melhor avaliação e destaca segurança ("Indicada para goldens adultos"); **Equilíbrio** usa uma nota combinada.

**RN08 – Agendamento**
- Datas dos próximos 14 dias; horários das 8h às 18h, de 30 em 30 minutos, com alguns ocupados de forma simulada.
- Reagendar e cancelar estão disponíveis até a data marcada.

**RN09 – Linguagem** (do manual de voz e tom)
Chamar o pet pelo nome; tratar o tutor por "você"; "tutor", nunca "dono"; "recompra", nunca "assinatura"; "lembrete", nunca "alerta"; atraso sem culpa; no máximo um "!" por tela; sem emoji na interface; números no padrão brasileiro (18,4 kg · R$ 89,90 · 07/11/2026 · 14h30).

## 13. Dados e integrações

**Sem integrações reais.** Os dados ficam no localStorage do navegador e os catálogos são fictícios, rotulados como tal. **[Confirmado]**

| Entidade | Campos principais |
|---|---|
| Tutor | nome (opcional), preferência de compra, consentimento (data), pagamento simulado (final do cartão) |
| Pet | id, nome, sexo, espécie, raça, idade (anos, meses), peso, castrado, condições de saúde[], foto/inicial, fase de vida (calculada), porte (calculado) |
| Registro | id, petId, tipo (vacina, consulta, exame, remédio), título, data, próxima data, local/veterinário, observações, dose/frequência (remédio) |
| Lembrete | id, petId, origem (registro ou recompra), título, data alvo, estado (calculado) |
| Produto (fictício) | id, nome, categoria, espécie, portes[], fases[], condições[], peso da embalagem |
| Oferta (fictícia) | produtoId, loja, preço, frete, prazo em dias, avaliação, em estoque |
| Recompra | id, petId, ofertaId, quantidade, data do pedido, status (ativa, adiada, desativada), histórico |
| Clínica (fictícia) | id, nome, bairro, distância, preço da consulta, horários ocupados |
| Agendamento | id, petId, clínicaId, motivo, data e hora, status |

## 14. Requisitos não funcionais

- **Responsividade:** mobile first (360 a 430 px). No desktop, a tela fica centralizada numa coluna de até 430 px.
- **Acessibilidade:** contraste de pelo menos 4,5:1 (tokens do manual), alvos de toque de 48 px, rótulo sempre visível nos campos, estado nunca só pela cor, foco visível (anel uva de 2 px), `aria-invalid` e `aria-describedby` nos erros.
- **Privacidade:** consentimento explícito no primeiro acesso, explicando que os dados do pet servem para personalizar; aviso de que é uma demo e os dados ficam só neste navegador.
- **Desempenho:** a navegação entre abas não tem tela de carregamento. Ações "de rede" simuladas mostram carregamento de até 600 ms.
- **Visual:** manual do AuCuidado, conforme [../06-identidade-visual/](../06-identidade-visual/).

## 15. Riscos, decisões e questões pendentes

| Tipo | Item |
|---|---|
| Risco | Regras de saúde ilustrativas podem ser lidas como orientação veterinária. *Mitigação:* rodapé "Conteúdo ilustrativo. Converse com o veterinário do [nome]." nas orientações. |
| Risco | A recompra que "segue se não houver resposta" pode parecer cobrança sem consentimento. *Mitigação:* resumo claro na ativação e aviso com 3 dias. É ponto central do teste de segurança. |
| Risco | Pesquisa com 3 tutores; o problema não está validado em escala. |
| Decisão | Protótipo sem backend; marketplace com lojas fictícias; agendamento simulado; vários pets. |
| Decisão | Preferência de compra como forma de atender as duas personas com o mesmo fluxo. **[Hipótese]** |
| Pendente | Assinatura da marca ("Cuidado para pets" repete "cuidado"); logo só em JPG, sem vetor. |
| Pendente | Validação veterinária das regras de vacina e de consumo de ração. |
| Pendente | Modelo de receita do marketplace (comissão, mídia, outro). |
