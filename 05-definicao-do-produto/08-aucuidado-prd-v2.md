> Projeto G2 · Personalização do relacionamento entre pet shops e tutores · Produto: **AuCuidado**

# AuCuidado: PRD v2 (protótipo de 28/11 e MVP real)

**Autor / Responsável:** Barbara Nascimento, Alice Rezende, Camila Ribeiro e Thays Soares
**Data:** 04/12/2026
**Versão:** 0.2
**Status:** Rascunho, decisões tomadas em entrevista guiada (grill-me) em 04/12/2026
**Substitui:** [06-aucuidado-prd.md](06-aucuidado-prd.md) (v0.1, 07/11/2026), mantido como histórico
**Base:** [04-aucuidado-one-pager.md](04-aucuidado-one-pager.md) · protótipo navegável [Design de app mobile](https://claude.ai/artifact/RJKiLKW8tDW8hac6xFnNFU) (versão de 28/11/2026) · [05-aucuidado-metas-de-usabilidade.md](05-aucuidado-metas-de-usabilidade.md) · [03-mapa-do-produto.md](03-mapa-do-produto.md) · [../06-identidade-visual/](../06-identidade-visual/)

**Legenda:** **[Confirmado]** decisão do grupo · **[Protótipo]** já implementado no protótipo de 28/11 · **[Ajuste]** mudança a fazer no protótipo antes do teste · **[MVP]** entra no MVP real · **[Roadmap]** depois do MVP · **[Relato]** vem da pesquisa qualitativa · **[Hipótese]** premissa a validar · **[Pendente]** em aberto

---

## 1. Visão geral

| | |
|---|---|
| **Produto** | AuCuidado, app mobile para tutores de pets |
| **Problema** | Tutores recebem orientações, ofertas e recomendações genéricas, que ignoram espécie, raça, idade e saúde do pet. Com a rotina corrida, os dados de saúde ficam espalhados e a ração acaba antes do esperado. |
| **Promessa** | "O AuCuidado conhece o seu pet." Cada orientação, lembrete e recomendação parte do perfil daquele animal. |
| **Este documento cobre** | **Parte A:** o protótipo navegável de 28/11, os ajustes antes do teste e o plano do teste. **Parte B:** o que falta para o MVP real, que um time de desenvolvimento vai construir. **[Confirmado]** |

### O que mudou desde a v0.1

| Tema | v0.1 (06) | v0.2 (este) |
|---|---|---|
| Abas | 4 (Início, Prontuário, Compras, Pet) | 5, com **Comunidade** |
| Cadastro do pet | 5 passos | 8 passos, só os 4 primeiros obrigatórios |
| Espécies | Cão e gato | Cão, gato, ave, peixe e "outros"; ave e peixe completos no MVP |
| Planos | Fora do escopo | Grátis e Plus. Tudo liberado no teste e cobrança no MVP |
| Comunidade | Fora do escopo | Fórum, perdidos e encontrados, adoção e atendimento público no protótipo; só atendimento público no MVP |
| Prontuário | 4 tipos | 4 tipos, foto da carteirinha, anexos de exame e resumo de saúde |
| Agendamento | Consultas e vacinas | Também banho, tosa, cuidados, passeio e cuidadores |
| Recompra sem resposta | Pedido segue | Pedido segue e pausa depois de 2 pedidos seguidos sem resposta |
| Conta | Fora do escopo | Login, dados, senha e endereço simulados no protótipo; reais no MVP |

---

# Parte A. Protótipo e teste

## 2. Contexto e evidências

| Fonte | O que diz | Tipo | Confiança |
|---|---|---|---|
| Pesquisa qualitativa, 30/10/2026, 3 tutores | 2 de 3 não lembram de nenhuma marca que tenha mostrado conhecer o pet | Relato | Baixa (amostra pequena) |
| Mesma pesquisa | 2 de 3 nunca receberam sugestão adequada à fase de vida ou à saúde do pet | Relato | Baixa |
| Mesma pesquisa | 1 recebeu recomendação fora de contexto (cirurgia cardíaca quando havia alternativas) | Relato | Baixa |
| Mesma pesquisa | Os 3 cadastrariam dados do pet em troca de recomendações e acharam útil a recompra automática | Relato | Baixa |
| Jornadas (Valdi e Juliana) | O momento crítico das duas jornadas é a **Evasão**: o produto acaba antes do esperado | Síntese do grupo | Média |

O problema ainda precisa ser validado em escala. O teste do protótipo serve para isso.

## 3. Público e personas

No protótipo há um único ator, o **tutor**. Veterinários, lojas, clínicas e ONGs existem só como dados fictícios. **[Confirmado]**

| | **Seu Valdi** (pet é bicho) | **Juliana** (pet é filho) |
|---|---|---|
| Perfil | 52 anos, mecânico, casa com quintal na periferia | 34 anos, analista de marketing, apartamento em SP |
| Pet | Thor, vira-lata, 7 anos | Mel, golden retriever, 4 anos |
| Motivação de compra | Preço | Segurança e confiança |
| Relação com saúde | Só em emergência; vacina em campanha | Rotina preventiva, veterinário de confiança |
| Maior medo | Gastar demais | O pet adoecer sem ela perceber |
| O que o app precisa mostrar | Preço e preço por kg, prevenção como economia, atendimento público, linguagem simples | Organização, histórico completo, recomendações com motivo |

**Situação de uso:** celular, em momentos curtos (intervalo do trabalho, fila, sofá à noite). Uma tarefa por vez.

## 4. Proposta de valor e planos

- **Benefício:** cuidar do pet de acordo com o que ele precisa, sem procurar informação em vários lugares.
- **Diferencial a validar [Hipótese]:** a mesma recompra antecipada resolve as duas pontas com argumentos diferentes: economia para o Valdi e tranquilidade para a Juliana. Isso aparece como **preferência de compra** (Economia · Equilíbrio · Qualidade), que muda a ordem das ofertas e o texto do argumento.

### Planos

| | **AuCuidado Grátis** | **AuCuidado Plus** |
|---|---|---|
| Preço | R$ 0,00 | R$ 14,90 por mês **[Hipótese]** |
| Pets | 1 | Mais de um |
| Prontuário, lembretes e agendamento | Sim | Sim |
| Compra avulsa | Sim | Sim |
| Recompra | Não | Sim |
| Foto da carteirinha | Não | Sim |
| Plano de saúde do pet, passeios, creche e cuidadores | Não | Sim |
| Comunidade e atendimento público | Sim | Sim |

- **No teste do protótipo, tudo fica liberado [Confirmado].** O Plus aparece só como vitrine, para medir o interesse (seção 5), e não bloqueia nenhuma tarefa.
- **No MVP real, a divisão acima vale como está no protótipo [Confirmado].**
- **Risco:** a recompra é a principal aposta de adesão do one-pager e fica no plano pago. O teste mede o interesse no Plus para checar se isso trava a adesão (seção 15).

## 5. Objetivos e métricas do teste

As metas são ligadas às metas de usabilidade (Nielsen). Os valores numéricos são **[Hipótese]** do grupo e servem de referência para o teste.

| Meta | Indicador no teste | Alvo |
|---|---|---|
| Facilidade de aprendizagem | Tempo para concluir o **caminho mínimo** do cadastro (passos 1 a 4, pulando os opcionais) sem ajuda | ≤ 2 min |
| Eficiência | Toques para registrar uma vacina a partir da home | ≤ 5 toques |
| Eficiência | Toques para confirmar uma recompra a partir do aviso | ≤ 2 toques |
| Memorização | Taxa de sucesso ao repetir uma tarefa (ex.: achar a última vacina) depois de outra tarefa | ≥ 90% |
| Segurança | Erros sem recuperação (dado perdido, compra indesejada) | 0 |
| Satisfação | SUS ao fim da sessão | ≥ 68 |
| Hipótese de negócio | % de participantes que ativam a recompra quando ela é oferecida | Registrar |
| Hipótese de negócio | Percepção de economia de tempo (escala 1 a 5) | Registrar |
| **Novo:** completude do perfil | % de participantes que preenchem os passos opcionais 5 a 8 em vez de pular | Registrar |
| **Novo:** disposição de pagar | Interesse no Plus a R$ 14,90 por mês (escala 1 a 5), perguntado depois de ver a vitrine | Registrar |
| **Novo:** uso da Comunidade | % de participantes que abrem a aba Comunidade sem ser pedido e qual seção usam | Registrar |

## 6. Escopo

### 6.1 Implementado no protótipo de 28/11 **[Protótipo]**

1. **Entrada:** boas-vindas, consentimento de uso dos dados do pet, login simulado e escolha de pet.
2. **Cadastro do pet em 8 passos:** espécie, nome e sexo, raça, idade e peso, vacinas e identificação, histórico de saúde, alimentação e preferência de compra.
3. **Vários pets**, com seletor no topo e lembretes somados entre todos os pets.
4. **Perfil do pet:** foto, dados, fase de vida e porte calculados, condições de saúde, veterinário, plano de saúde, orientações com motivo e preferência de compra.
5. **Prontuário:** resumo de saúde, vacinas, consultas, exames (com anexos) e remédios. Permite criar, editar e excluir com "Desfazer", e detecta duplicidade. Também há foto da carteirinha com leitura simulada.
6. **Lembretes** com estados Atrasado, Vencendo, Agendada e Em dia, e ação de um toque.
7. **Agendamento em 3 etapas:** consultas, vacinas, banho, tosa e cuidados, passeio e cuidadores, em locais fictícios.
8. **Compras:** recomendações com "Por que para o [nome]", ofertas de 3 lojas fictícias, recompra com aviso (confirmar, adiar, alterar, cancelar), compra avulsa, alimentação natural e histórico de pedidos.
9. **Comunidade:** fórum, perdidos e encontrados, adoção e atendimento público, todos simulados.
10. **Planos** Grátis e Plus, com paywall.
11. **Conta:** dados cadastrais, senha, endereço de entrega e saída da conta, todos simulados.
12. **Tela "Sobre esta demo"**, com "Simular aviso de recompra" e "Recomeçar demo".

### 6.2 Ajustes no protótipo antes do teste **[Ajuste]**

| # | Ajuste | Motivo |
|---|---|---|
| AJ01 | Liberar todas as funções do Plus no teste. O paywall vira vitrine, com "Conhecer o Plus" e preço, e não bloqueia a tarefa. | Decisão "tudo grátis no teste" |
| AJ02 | Botão "Pular" nos passos 5, 6, 7 e 8 do cadastro (hoje ele só existe no último). Os passos 1 a 4 continuam obrigatórios. | Meta de 2 minutos no caminho mínimo |
| AJ03 | Remover da tela de boas-vindas os links "Sou médico(a) veterinário(a)" e "Sou parceiro vendedor", que levam a arquivos que não existem. | Portais estão no roadmap |
| AJ04 | Mudar a regra de pedido automático: em vez de até 3 pedidos seguidos sem resposta, a recompra **pausa depois de 2** e pede confirmação (RN06). | Alinhar à regra do MVP |
| AJ05 | Incluir no Perfil do pet um aviso para completar os dados pulados ("Complete o perfil do [nome] para receber orientações melhores"). | Recuperar dados dos passos pulados |

### 6.3 MVP real **[MVP]**

O MVP real inclui tudo de 6.1, com os ajustes de 6.2, e acrescenta:

1. **Login, conta e LGPD completa:** autenticação real, dupla validação, recuperação de senha, política de privacidade e termos visíveis, opt-in e opt-out por tipo de dado sensível, revogação do consentimento, exportação e exclusão de dados e encerramento da conta.
2. **Pagamento e checkout reais:** cobrança do Plus, cobrança dos pedidos de recompra e compras avulsas, cartões salvos e histórico de transações.
3. **Integração com lojas e clínicas parceiras:** catálogo, preço, estoque e pedidos das lojas via API; agenda real das clínicas; envio de dados ao parceiro só com consentimento do tutor.
4. **Notificações push:** lembretes e aviso de recompra fora do app.
5. **Ave e peixe completos:** catálogo de produtos, calendário de cuidados e vacinas (quando houver) e regras de consumo, todos com validação veterinária. "Outros" continua como texto livre, com prontuário, lembretes e dicas gerais, sem compras.
6. **Atendimento público:** conteúdo curado de serviços públicos e de baixo custo (castração, consultas, vacinação, SinPatinhas), por região.

### 6.4 Roadmap (depois do MVP) **[Roadmap]**

- Fórum, perdidos e encontrados e adoção, que exigem moderação, denúncia e parceria com ONGs.
- Cálculo de dose de medicamento pelo peso. Ficou fora por risco de ser lido como prescrição veterinária.
- Inteligência de dados: segmentação, relatórios de comportamento e previsão de demanda e de churn para a equipe, pet shops e parceiros.
- Portal do veterinário (consultar a carteira do pet, registrar consultas e receitas) e portal do parceiro (catálogo, pedidos, campanhas e relatórios).
- Integração com laboratórios, campanhas de vacinação do bairro, carteira digital compartilhável (QR) e programa de fidelidade.

### 6.5 Fora do escopo **[Confirmado]**

Telemedicina, diagnóstico ou indicação de tratamento, modo escuro e venda direta pelo AuCuidado (o app conecta tutores a lojas parceiras).

## 7. Jornadas e fluxos

### 7.1 Primeiro acesso e cadastro do pet

```mermaid
flowchart TD
  A[Boas-vindas] --> B[Consentimento de uso dos dados do pet]
  B -->|Concordo| C[1. Espécie]
  B -->|Agora não| B2[Explica que o app precisa do perfil para personalizar] --> A
  C --> D[2. Nome e sexo]
  D --> E[3. Raça ou SRD]
  E --> F[4. Idade e peso]
  F --> G{Dados válidos?}
  G -->|Não| G2[Mensagem que diz o que corrigir] --> F
  G -->|Sim| H[5. Vacinas e identificação]
  H --> I[6. Histórico de saúde]
  I --> J[7. Alimentação]
  J --> K[8. Preferência de compra]
  H -. Pular .-> I
  I -. Pular .-> J
  J -. Pular .-> K
  K -. Pular .-> L
  K --> L[Perfil pronto e 3 primeiros cuidados]
  L --> M[Início]
```

Se o tutor sair no meio, o rascunho fica salvo e, ao voltar, o app pergunta: "Continuar o cadastro do Thor?"

### 7.2 Recompra

```mermaid
flowchart TD
  A[Lembrete: ração acaba em cerca de X dias] --> B[Ver ofertas]
  B --> C[Comparar 3 lojas: preço, preço por kg, prazo, avaliação]
  C --> D[Escolher oferta]
  D --> E{Ativar recompra?}
  E -->|Não| F[Comprar só desta vez] --> G[Pedido confirmado]
  E -->|Sim| H[Configurar: quantidade 1 a 5, duração, frete e total]
  H --> G
  G --> I[Aviso 3 dias antes do próximo pedido]
  I --> J{Tutor decide}
  J -->|Confirmar| G
  J -->|Adiar| K[3, 7 ou 14 dias] --> I
  J -->|Alterar| C
  J -->|Cancelar| L[Confirma cancelamento] --> M[Recompra desativada; pode ativar de novo]
  J -->|Não responde| N{2 pedidos seguidos sem resposta?}
  N -->|Não| G
  N -->|Sim| O[Recompra pausada; pede confirmação para continuar]
```

### 7.3 Agendamento

```mermaid
flowchart TD
  A[Lembrete, atalho Agendar ou Prontuário] --> B[Motivo: consulta, vacina, cuidados, passeio]
  B --> C[Etapa 1: Onde?]
  C --> D[Etapa 2: Quando? dia e horário]
  D --> E{Horário livre?}
  E -->|Não| F[Mostra o próximo horário livre] --> D
  E -->|Sim| G[Etapa 3: Revisar e confirmar]
  G --> H[Agendado: aparece no prontuário e nos lembretes]
  H --> I{Precisa mudar?}
  I -->|Reagendar| D
  I -->|Cancelar| J[Confirma e o lembrete volta a pendente]
```

## 8. Telas e navegação

**Navegação inferior fixa com 5 abas [Protótipo]:** Início · Prontuário · Compras · Comunidade · Pet. No topo de todas as abas ficam o **seletor de pet** e o **sino de lembretes**. O sino mostra quantos itens estão atrasados ou vencendo, somados entre todos os pets. Ao tocar em um lembrete de outro pet, o app troca o pet selecionado.

| ID | Tela | Finalidade | Ação principal | Estados relevantes |
|---|---|---|---|---|
| T01 | Boas-vindas | Apresentar a promessa | "Cadastrar meu pet" | Rascunho: "Continuar o cadastro do Thor" / "Começar de novo"; "Já tenho conta. Entrar" |
| T02 | Consentimento | Explicar o uso dos dados do pet | "Concordo e continuar" | "Agora não": explicação e volta |
| T03 | Entrar | Login | "Entrar" | Simulado no protótipo; real no MVP |
| T04 | Escolher pet | "Qual pet você quer acessar?" | Tocar no pet | "Adicionar outro pet" |
| T05 | Cadastro (8 passos) | Perfil do pet | "Continuar" | "Passo X de 8"; erro por campo; "Pular" nos passos 5 a 8 [Ajuste] |
| T06 | Perfil pronto | Mostrar valor imediato | "Ir para o início" | 3 primeiros cuidados com "Por quê:"; "Cadastrar outro pet" |
| T07 | Início | Resumo do dia do pet | Ação do próximo cuidado | "Tudo em dia com o [nome]"; banner (1 por sessão); dica do dia |
| T08 | Prontuário | Resumo de saúde e histórico | "Registrar" | Filtros; agrupado por mês; vazio por tipo; rascunho não salvo |
| T09 | Registrar ou editar | Vacina, consulta, exame, remédio ou foto da carteirinha | "Salvar" | Erro por campo; duplicidade; anexos |
| T10 | Detalhe do registro ou agendamento | Ver, editar, excluir, reagendar | "Editar" | Excluir com "Desfazer" por 5 s |
| T11 | Compras | Recompra, recomendações e pedidos | "Ver ofertas" / "Revisar recompra" | Recompra ativa, sem recompra ou cancelada; alimentação natural |
| T12 | Ofertas | Comparar 3 lojas | "Escolher" | Ordenação; "Sem estoque agora"; "Economiza R$ X por mês" |
| T13 | Configurar recompra | Quantidade, duração, frete, total, entrega | "Ativar recompra" / "Comprar só desta vez" | Resumo de valor e data |
| T14 | Aviso de recompra | Decidir antes do pedido | "Confirmar recompra" | Adiar, Alterar, Cancelar; pausada [Ajuste] |
| T15 | Agendar (3 etapas) | Onde, quando, revisar | "Confirmar agendamento" | Sem horário; link para atendimento público |
| T16 | Lembretes | Todos os lembretes | Ação de cada lembrete | Filtro por pet; Atrasados, Vencendo, Em dia; vazio |
| T17 | Comunidade | Fórum, perdidos, adoção, atendimento público, plano | Abrir seção | Simulado no protótipo; só atendimento público no MVP |
| T18 | Perfil do pet | Dados, saúde, orientações, preferência | "Editar perfil" | Sem condições: "Nenhuma"; aviso para completar perfil [Ajuste] |
| T19 | Minha conta | Dados, senha, endereço, plano, sair | Editar item | Simulado no protótipo; real no MVP, com direitos LGPD |
| T20 | Planos | Comparar Grátis e Plus | "Conhecer o Plus" | Vitrine no teste [Ajuste] |
| T21 | Sobre esta demo | Conduzir o teste | "Recomeçar demo" | Só no protótipo |

## 9. Requisitos funcionais

### 9.1 Protótipo (com ajustes)

| ID | Requisito | Prioridade | Status |
|---|---|---|---|
| RF01 | Cadastro em 8 passos. Os passos 1 a 4 (espécie, nome e sexo, raça, idade e peso) são obrigatórios; os passos 5 a 8 podem ser pulados | Alta | Protótipo + AJ02 |
| RF02 | Salvar rascunho do cadastro e de registros e oferecer continuar | Alta | Protótipo |
| RF03 | Calcular fase de vida e porte a partir do perfil (RN01, RN02) | Alta | Protótipo |
| RF04 | Mostrar 3 primeiros cuidados depois do cadastro, cada um com o motivo e, quando houver, um botão de solução | Alta | Protótipo |
| RF05 | Gerar registros a partir das respostas do cadastro (vacina, remédio, internação, ração) | Alta | Protótipo |
| RF06 | Vários pets, com seletor que mantém a aba atual e lembretes somados entre os pets | Alta | Protótipo (liberado no teste por AJ01) |
| RF07 | Início com card do pet, próximo cuidado, atalhos "Registrar vacina", "Minha recompra" e "Agendar", até 3 lembretes e dica do dia | Alta | Protótipo |
| RF08 | Prontuário com resumo de saúde, 4 tipos de registro, filtros e agrupamento por mês | Alta | Protótipo |
| RF09 | Criar, editar e excluir registros, com "Desfazer" por 5 s e aviso de duplicidade | Alta | Protótipo |
| RF10 | Validar datas, pesos, idades, microchip e campos obrigatórios com mensagem que diz como corrigir (RN03) | Alta | Protótipo |
| RF11 | Lembretes com estado em ícone e palavra e ação de um toque | Alta | Protótipo |
| RF12 | Recomendações filtradas pelo perfil, com "Por que para o [nome]" (RN07) | Alta | Protótipo |
| RF13 | Ofertas de 3 lojas com preço, preço por kg, frete, prazo e avaliação; ordem inicial pela preferência de compra | Alta | Protótipo |
| RF14 | Prever quando a ração acaba e avisar com 7 dias de antecedência (RN05) | Alta | Protótipo |
| RF15 | Ativar recompra com resumo de produto, quantidade, loja, valor, data e pagamento | Alta | Protótipo |
| RF16 | Aviso 3 dias antes de cada pedido com Confirmar, Adiar (3, 7 ou 14 dias), Alterar e Cancelar; pausa depois de 2 pedidos sem resposta | Alta | Protótipo + AJ04 |
| RF17 | Agendamento em 3 etapas para consultas, vacinas, cuidados e passeios, com reagendar e cancelar | Média | Protótipo |
| RF18 | Perfil editável; editar peso ou idade recalcula orientações e troca a ração da recompra se ela deixar de ser compatível | Média | Protótipo |
| RF19 | Foto da carteirinha com leitura simulada e datas editáveis (cão e gato) | Média | Protótipo |
| RF20 | Comunidade: fórum, perdidos e encontrados, adoção e atendimento público, simulados | Média | Protótipo |
| RF21 | Planos Grátis e Plus como vitrine, sem bloquear tarefas no teste | Média | AJ01 |
| RF22 | Conta simulada: dados, senha, endereço e sair | Baixa | Protótipo |
| RF23 | Tela "Sobre esta demo" com "Simular aviso de recompra" e "Recomeçar demo" | Média | Protótipo |
| RF24 | Banner dentro do app para aviso de recompra ou lembrete atrasado, no máximo 1 por sessão | Baixa | Protótipo |
| RF25 | Sem links para portais do veterinário e do parceiro | Baixa | AJ03 |

### 9.2 MVP real

| ID | Requisito | Prioridade |
|---|---|---|
| RM01 | Cadastro e login do tutor com e-mail e senha, dupla validação e recuperação de senha | Alta |
| RM02 | Política de privacidade e termos sempre acessíveis; consentimento registrado com data e versão | Alta |
| RM03 | Opt-in e opt-out por tipo de dado sensível (saúde, localização, compartilhamento com parceiros) | Alta |
| RM04 | Revogar consentimento, exportar dados (arquivo legível), corrigir dados, excluir dados e encerrar a conta | Alta |
| RM05 | Dados sensíveis criptografados em trânsito e em repouso; dados anonimizados para análises | Alta |
| RM06 | Cobrança do Plus (mensal) com cancelamento a qualquer momento, pelo próprio app | Alta |
| RM07 | Checkout real para compras avulsas e pedidos de recompra, com cartões salvos e histórico de transações | Alta |
| RM08 | Regras de plano aplicadas: Grátis com 1 pet e sem recompra; Plus com os recursos da seção 4 | Alta |
| RM09 | Integração com lojas parceiras: catálogo, preço, estoque, criação e acompanhamento de pedidos | Alta |
| RM10 | Integração com agendas de clínicas e serviços parceiros: horários reais, confirmação e cancelamento | Alta |
| RM11 | Compartilhar dados do pet com o parceiro só com consentimento do tutor, por parceiro | Alta |
| RM12 | Notificações push de lembretes e avisos de recompra, com controle de frequência pelo tutor | Alta |
| RM13 | Ave e peixe completos: catálogo, calendário de cuidados e regras de consumo, com validação veterinária | Média |
| RM14 | Atendimento público curado por região, com fonte e data de atualização | Média |
| RM15 | Avisar o tutor por push e e-mail quando a recompra for pausada por falta de resposta | Alta |

## 10. Histórias de usuário

- **HU01:** Como tutor com pouco tempo, quero cadastrar meu pet só com o essencial e completar o resto depois, para começar a usar o app rápido.
- **HU02:** Como tutor de mais de um pet, quero alternar entre eles, para cuidar de cada um de acordo com o que ele precisa.
- **HU03:** Como Juliana, quero ver todo o histórico de saúde da Mel em um só lugar, para não depender da memória nem de papéis espalhados.
- **HU04:** Como tutor, quero registrar uma vacina em poucos toques, para manter o prontuário atualizado.
- **HU05:** Como Seu Valdi, quero comparar o preço por kg da ração em lojas diferentes, para gastar menos sem trocar de ração toda hora.
- **HU06:** Como tutor, quero ser avisado antes de a ração acabar, para não ser pego de surpresa.
- **HU07:** Como tutor, quero confirmar, adiar, alterar ou cancelar uma recompra antes da cobrança, para ter controle sobre o que gasto.
- **HU08:** Como tutor, quero saber por que um produto foi recomendado, para confiar na sugestão.
- **HU09:** Como Juliana, quero agendar a vacina atrasada direto do lembrete, para resolver na hora.
- **HU10:** Como tutor, quero desfazer uma exclusão feita sem querer, para não perder dados do meu pet.
- **HU11:** Como Seu Valdi, quero achar castração e vacina gratuitas ou de baixo custo perto de mim, para cuidar do Thor sem gastar muito.
- **HU12:** Como tutor, quero que a recompra pare se eu ficar sem responder, para não pagar por pedidos que não quero.
- **HU13:** Como tutor, quero exportar ou excluir os dados meus e do meu pet, para ter controle sobre o que o app guarda. *(MVP)*
- **HU14:** Como tutor, quero entender o que o Plus oferece antes de pagar, para decidir se vale a pena.

## 11. Critérios de aceite

Os critérios CA01 a CA13 do [06-aucuidado-prd.md](06-aucuidado-prd.md) continuam valendo. Abaixo estão os que mudam e os novos.

**CA01 – Cadastro mínimo (HU01), substitui o CA01 do 06**
Dado que o tutor está no cadastro,
quando preenche espécie, nome e sexo, raça, idade e peso válidos e toca em "Pular" nos passos 5 a 8,
então o app mostra "Perfil do [nome] pronto!" com 3 cuidados que citam o nome e o motivo de cada um.

**CA14 – Completar perfil depois (HU01)**
Dado que o tutor pulou os passos 5 a 8,
quando abre a aba Pet,
então vê "Complete o perfil do [nome] para receber orientações melhores" e, ao tocar, volta ao primeiro passo pulado com os dados já preenchidos.

**CA15 – Recompra pausada (HU12)**
Dado uma recompra ativa,
quando 2 pedidos seguidos são feitos sem que o tutor responda ao aviso,
então o próximo pedido não é feito, a recompra fica como "Pausada" e aparece "A recompra da ração do [nome] está pausada. Quer continuar?" com "Continuar recompra" e "Cancelar".

**CA16 – Plus como vitrine no teste (HU14)**
Dado o protótipo em modo teste,
quando o tutor toca em um recurso do Plus (segundo pet, recompra, foto da carteirinha),
então o recurso funciona, e um selo "Plus" indica que no app real ele é pago.

**CA17 – Atendimento público (HU11)**
Dado a aba Comunidade,
quando o tutor abre "Atendimento público",
então vê os serviços com tipo (castração, vacinação, consulta), preço ("Gratuito" ou valor), endereço e fonte, e um destaque para o que combina com o perfil do pet.

**CA18 – Sem links quebrados**
Dado a tela de boas-vindas,
então não há links para "Sou médico(a) veterinário(a)" nem "Sou parceiro vendedor".

**CA19 – Excluir dados (HU13, MVP)**
Dado um tutor logado,
quando pede para excluir a conta e confirma,
então recebe a confirmação por e-mail, perde o acesso imediatamente e os dados pessoais e do pet são apagados ou anonimizados no prazo definido na política.

**CA20 – Exportar dados (HU13, MVP)**
Dado um tutor logado,
quando pede para exportar os dados,
então recebe um arquivo com dados do tutor, pets, registros, pedidos e consentimentos.

## 12. Regras de negócio

Os valores de saúde e consumo são **ilustrativos [Pendente: validação veterinária]**. Os valores abaixo são os que o protótipo implementa.

**RN01 – Fase de vida**
- Filhote: menos de 12 meses; menos de 18 meses para cães Golden retriever, Labrador, Pastor alemão e Border collie.
- Idoso: cão a partir de 7 anos; gato e demais espécies a partir de 10 anos.
- Adulto: o restante.

**RN02 – Porte (só cães, pelo peso)**
Pequeno abaixo de 10 kg · Médio de 10 a 25 kg · Grande acima de 25 kg.

**RN03 – Validação do cadastro**
- Nome obrigatório, até 30 caracteres. Sexo obrigatório, usado na concordância dos textos ("o Thor", "a Mel").
- Idade: anos de 0 a 30 e meses de 0 a 11, com pelo menos 1 mês no total.
- Peso com vírgula decimal: cão de 0,5 a 90 kg; gato de 0,3 a 15 kg; demais espécies de 0,01 a 200 kg.
- Microchip: só números, 15 dígitos.
- Datas de vacina e de última compra não podem ser futuras. Próxima dose não pode ser antes da aplicação. Fim do remédio não pode ser antes do início.
- Pacote de ração de 0,1 a 50 kg.
- Conta: e-mail com @ e domínio; celular com 10 ou 11 dígitos; senha com pelo menos 6 caracteres; CEP com 8 dígitos; UF com 2 letras.

**RN04 – Vacinas**
- Cão: V10, Antirrábica, Gripe canina, Giárdia e Leishmaniose. Gato: V4, V5 e Antirrábica. Próxima dose sugerida em 1 ano.
- Estados: data passada é "Atrasado"; até 30 dias, "Vencendo"; com agendamento futuro, "Agendada".
- Quem respondeu "Não" ou "Não sei" sobre vacinas em dia e não tem registro vê "Atrasadas · sem registro em dia".
- Ave e peixe: calendário a definir no MVP com veterinário (RM13).

**RN05 – Previsão de ração**
- Consumo diário: os gramas informados no cadastro. Sem esse dado, peso × fator (g por kg por dia):

  | Espécie | Filhote | Adulto | Idoso |
  |---|---|---|---|
  | Cão | 25 | 15 | 12 |
  | Gato | 20 | 12 | 12 |

- Restante = gramas restantes − consumo × dias desde a compra.
- Estados: acabou é "Atrasada · acabou há N dias"; faltam até 7 dias é "Vencendo"; mais que isso é "Em dia".

**RN06 – Recompra**
- Data do pedido = data em que a ração acaba − prazo de entrega da loja − 2 dias de folga, nunca antes de hoje.
- O aviso aparece 3 dias antes da data do pedido.
- Sem resposta, o pedido segue na data avisada. **Depois de 2 pedidos seguidos sem resposta, a recompra pausa** e pede confirmação. **[Confirmado]**
- Duração = peso do pacote × 1000 × quantidade ÷ consumo diário. Itens que não são ração têm duração fixa: antipulgas 90 dias, vermífugo 120, petisco 30, xampu 60.
- Quantidade de 1 a 5. Adiar move a data em 3, 7 ou 14 dias. Cancelar sempre pede confirmação e é reversível ("Ativar de novo").
- Valor exibido = preço × quantidade + frete, no formato R$ 0,00.

**RN07 – Recomendações e ofertas**
- Só aparecem produtos compatíveis com espécie, porte e fase de vida. No protótipo, ave, peixe e outros não recebem produtos; no MVP, ave e peixe passam a receber (RM13).
- Com "Alergia alimentar" marcada, petiscos e alimentação natural ficam de fora, e só aparecem rações que tratam a condição. Ração light e hipoalergênica só aparecem para quem marcou a condição.
- Nunca recomendar procedimento médico.
- Ordenação: **Economia** por menor preço por kg; **Qualidade** por melhor avaliação; **Equilíbrio** por 0,5 × preço normalizado invertido + 0,5 × avaliação normalizada. Itens em estoque vêm primeiro.
- "Economiza R$ X por mês" = (preço mais caro − preço) ÷ kg × consumo × 30 ÷ 1000, exibido só se for de pelo menos R$ 1.
- Lojas fictícias do protótipo:

  | Loja | Preço (× base) | Prazo | Avaliação | Frete |
  |---|---|---|---|---|
  | Lojinha do Bairro | 1,07 | 1 dia | 4,8 | Grátis |
  | PetMais Online | 0,93 | 3 dias | 4,4 | R$ 9,90 |
  | Agropecuária Boa Vista | 1,00 | 2 dias | 4,6 | R$ 12,90 (grátis acima de R$ 130) |

**RN08 – Agendamento**
- Próximos 14 dias; horários das 8h às 18h, de 30 em 30 minutos; domingo fechado; parte dos horários ocupada de forma simulada.
- Sem horário no dia, o app mostra o próximo livre em até 15 dias.
- Reagendar e cancelar ficam disponíveis até a data marcada.
- Preços de referência (protótipo): vacinas de R$ 60 (Antirrábica) a R$ 180 (Leishmaniose); banho R$ 60, tosa R$ 80, banho e tosa R$ 120, multiplicados pelo porte (1 · 1,3 · 1,6); retorno custa metade da consulta e check-up, 1,8 vez.

**RN09 – Motor de orientações**
- Regras fixas a partir do perfil, cada uma com um "porque" que cita o dado usado ("você marcou sobrepeso no perfil do Thor").
- Ordem de prioridade: respostas do cadastro (vacinas, remédios, internação, castração), depois condições de saúde, fase de vida, raça, porte e espécie; por fim, cuidados gerais (antipulgas, vacinas anuais).
- Toda orientação traz o rodapé "Conteúdo ilustrativo. Converse com o veterinário do [nome]." e nunca afirma doença nem indica tratamento.

**RN10 – Planos**
- Teste do protótipo: tudo liberado, com selo "Plus" nos recursos pagos.
- MVP: Grátis com 1 pet e sem recompra, foto da carteirinha, plano de saúde ou passeios; Plus com tudo, a R$ 14,90 por mês **[Hipótese]**.

**RN11 – Linguagem** (manual de voz e tom)
Chamar o pet pelo nome; tratar o tutor por "você"; "tutor", nunca "dono"; "recompra", nunca "assinatura"; "lembrete", nunca "alerta"; atraso sem culpa; no máximo um "!" por tela; sem emoji na interface; números no padrão brasileiro (18,4 kg · R$ 89,90 · 04/12/2026 · 14h30).

## 13. Dados e integrações

### Protótipo

Sem integrações reais. Os dados ficam no navegador (`localStorage['aucuidado-demo-v1']`), e os catálogos, lojas, clínicas, veterinários e ONGs são fictícios e rotulados como tal.

| Entidade | Campos principais |
|---|---|
| Tutor | nome, e-mail, telefone, endereço, preferência de compra, plano, data do consentimento |
| Pet | nome, sexo, espécie (cão, gato, ave, peixe, outro), raça, idade, peso, castrado, microchip, condições de saúde, remédios, internação, vacinas em dia, alimentação, ração (produto, pacote, g/dia, data da compra), veterinário, plano de saúde, foto |
| Registro | tipo (vacina, consulta, exame, remédio), título, data, próxima data, local, valor, resultado, anexos, observações |
| Recompra | oferta, quantidade, data do pedido, status (ativa, pausada, desativada), histórico |
| Pedido | itens, loja, valor, data, origem (avulso ou recompra) |
| Agendamento | pet, local, motivo, data e hora, status |
| Comunidade | tópicos e respostas do fórum, avisos de perdidos, interesses de adoção |

### MVP real

| Integração | Para quê | Observação |
|---|---|---|
| Autenticação | Login, dupla validação, recuperação de senha | RM01 |
| Meio de pagamento | Plus, compras avulsas e recompra | RM06, RM07 |
| API de lojas parceiras | Catálogo, preço, estoque, pedidos | RM09 |
| API de agendas de clínicas e serviços | Horários e confirmação | RM10 |
| Push | Lembretes e avisos | RM12 |
| Base de serviços públicos | Atendimento público por região | RM14; curadoria manual no início |

## 14. Requisitos não funcionais

- **Responsividade:** mobile first (360 a 430 px). No desktop, coluna centralizada de até 430 px.
- **Acessibilidade:** contraste de pelo menos 4,5:1, alvos de toque de 48 px, rótulo sempre visível, estado nunca só pela cor, foco visível, Esc e foco preso nos overlays, `aria-invalid` e `aria-describedby` nos erros.
- **Privacidade (protótipo):** consentimento no primeiro acesso e aviso de que é uma demo e os dados ficam só neste navegador.
- **Privacidade (MVP):** LGPD completa (RM02 a RM05), privacy by design e dados de saúde do pet tratados como sensíveis.
- **Desempenho:** troca de abas sem tela de carregamento; ações "de rede" simuladas com até 600 ms.
- **Visual:** manual do AuCuidado, conforme [../06-identidade-visual/](../06-identidade-visual/).

## 15. Riscos, decisões e pendências

| Tipo | Item |
|---|---|
| Risco | Recompra no plano pago pode travar a adesão, que é a principal hipótese do one-pager. *Mitigação:* medir interesse no Plus no teste e revisar a divisão de planos antes do MVP. |
| Risco | Regras de saúde ilustrativas podem ser lidas como orientação veterinária. *Mitigação:* rodapé em todas as orientações e dose por peso fora do MVP. |
| Risco | Pedido automático sem resposta pode parecer cobrança sem consentimento. *Mitigação:* aviso 3 dias antes, pausa após 2 pedidos sem resposta e aviso por push e e-mail no MVP. |
| Risco | Cadastro de 8 passos pode cansar. *Mitigação:* só 4 obrigatórios e convite para completar depois. |
| Risco | Ave e peixe completos dependem de catálogo de parceiros e validação veterinária que o grupo ainda não tem. |
| Risco | Pesquisa com 3 tutores; o problema não está validado em escala. |
| Decisão | Protótipo com tudo liberado no teste; Plus como vitrine. |
| Decisão | MVP com login e LGPD completa, pagamento real, integrações com lojas e clínicas, push, ave e peixe completos e atendimento público. |
| Decisão | Fórum, perdidos, adoção, dose por peso, inteligência de dados e portais vão para o roadmap. |
| Pendente | Validação veterinária das regras de vacina, consumo de ração e orientações, para todas as espécies. |
| Pendente | Modelo de receita com lojas parceiras (comissão, mídia ou outro), além do Plus. |
| Pendente | Preço do Plus: R$ 14,90 a validar no teste. |
| Pendente | Assinatura da marca ("Cuidado para pets" repete "cuidado"). |

## 16. Registro das decisões desta versão

Entrevista guiada (grill-me) em 04/12/2026.

| # | Pergunta | Decisão |
|---|---|---|
| 1 | O que fazer com o PRD 06 | Novo arquivo v0.2; o 06 fica como histórico |
| 2 | Escopo | O app inteiro do protótipo de 28/11 |
| 3 | Finalidade | Documentar o protótipo e o teste e especificar o MVP real |
| 4 | Formato | Mesma estrutura do 06 |
| 5 | Plus no teste | Tudo grátis; Plus como vitrine |
| 6 | Cadastro | 8 passos, só 4 obrigatórios; meta de 2 min no caminho mínimo |
| 7 | MVP real | Login e LGPD completa, pagamento real, integração com lojas e clínicas, push |
| 8 | Espécies | Ave e peixe completos no MVP; "Outros" sem compras |
| 9 | Plus no MVP | Como no protótipo (vários pets, recompra, carteirinha, plano de saúde, passeios) |
| 10 | Recompra sem resposta | Segue e pausa depois de 2 pedidos seguidos sem resposta |
| 11 | Itens fora do MVP | Roadmap; remover links quebrados dos portais |
| 12 | Comunidade | Só atendimento público no MVP |
| 13 | Métricas | As do 06 mais completude do perfil, interesse no Plus e uso da Comunidade |
| 14 | Personas e preço | Valdi e Juliana; Plus a R$ 14,90 como hipótese |
