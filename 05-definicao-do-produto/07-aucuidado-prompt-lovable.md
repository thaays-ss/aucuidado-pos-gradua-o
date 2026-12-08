> Projeto G2 · Personalização do relacionamento entre pet shops e tutores · Produto: **AuCuidado**

# AuCuidado: prompt de prototipação para o Lovable

**Data:** 07/11/2026 · **Base:** [06-aucuidado-prd.md](06-aucuidado-prd.md)

**Como usar:** copie todo o bloco abaixo e cole como primeira mensagem de um projeto novo no Lovable. Se o Lovable cortar o texto por tamanho, mande primeiro até a seção TELAS E NAVEGAÇÃO e, numa segunda mensagem, o restante. Depois, suba o logo ([../06-identidade-visual/logo/aucuidado-logo-v1.jpg](../06-identidade-visual/logo/aucuidado-logo-v1.jpg)) e peça: "Use esta imagem como logo na tela de boas-vindas".

---

```text
Crie um PROTÓTIPO NAVEGÁVEL, mobile first, do app AuCuidado, em português do Brasil. Não use backend, autenticação nem Supabase: todos os dados são simulados e ficam salvos no localStorage do navegador. Use React + TypeScript + Tailwind, com ícones lucide-react.

==================================================
CONTEXTO E OBJETIVO
==================================================
O AuCuidado é um app para tutores de cães e gatos com rotina corrida. Problema: os tutores recebem orientações e ofertas genéricas, que ignoram espécie, raça, idade e saúde do pet, e os dados de saúde ficam espalhados. Promessa da marca: "O AuCuidado conhece o seu pet." Toda orientação, lembrete e recomendação parte do perfil daquele animal e explica o porquê.

O protótipo será usado para testar usabilidade com tutores reais. Ele precisa funcionar de ponta a ponta com dados fictícios e nunca fingir integração real.

Duas personas-limite precisam se sentir atendidas:
- Seu Valdi, 52 anos, mecânico, cachorro Thor (vira-lata, 7 anos). Quer gastar pouco, compara preço por kg, linguagem simples.
- Juliana, 34 anos, analista de marketing, cachorra Mel (golden retriever, 4 anos). Quer organização, histórico completo e segurança.

==================================================
ESCOPO DO MVP
==================================================
INCLUÍDO:
1. Onboarding guiado com cadastro mínimo do pet e primeiras orientações.
2. Vários pets por tutor, com seletor no topo e "Adicionar outro pet".
3. Perfil inteligente do pet (fase de vida, porte, condições de saúde, orientações com motivo).
4. Prontuário: vacinas, consultas, exames e remédios (criar, editar, excluir com desfazer, ordem cronológica).
5. Lembretes com estado (Em dia / Vencendo / Atrasado) e ação em um toque.
6. Recomendações e recompra em MARKETPLACE: ofertas de 3 lojas fictícias por produto, com aviso antes de cada recompra e opções de confirmar, adiar, alterar ou cancelar.
7. Agendamento simulado de vacina ou consulta em clínicas fictícias.
8. Tela "Sobre esta demo" para conduzir o teste.

NÃO CRIE: login, senha, cadastro de tutor com CPF, banco de dados, pagamento real ou formulário de cartão, push notifications reais, upload de arquivos, chat, telemedicina, área do veterinário, painel de lojas, plano de saúde, hotel ou passeador, fidelidade, modo escuro, espécies além de cão e gato.

==================================================
ATORES E JORNADAS
==================================================
Ator único: o tutor. Lojas e clínicas existem só como dados fictícios.

Jornada 1 – Primeiro acesso:
Boas-vindas → Consentimento → Onboarding (5 passos) → "Perfil do [nome] pronto!" com 3 orientações → app gera histórico simulado → Início.
Se o tutor sair no meio do onboarding, o rascunho fica salvo; na volta, a tela de boas-vindas mostra "Continuar o cadastro do [nome]".

Jornada 2 – Registrar vacina: Início → atalho "Registrar vacina" → formulário → Salvar → aparece no topo do prontuário e o lembrete vira "Em dia". No máximo 5 toques.

Jornada 3 – Recompra: lembrete "Ração acaba em cerca de 5 dias" → "Ver ofertas" → comparar 3 lojas → escolher → "Comprar só desta vez" ou "Ativar recompra" → resumo → confirmado. Antes de cada recompra seguinte, um aviso permite Confirmar, Adiar (3, 7 ou 14 dias), Alterar (produto, quantidade ou loja) ou Cancelar (com confirmação e opção "Ativar de novo").

Jornada 4 – Agendar: lembrete "V10 atrasada há 4 dias" → "Agendar" → escolher clínica → data (próximos 14 dias) → horário → revisar → confirmar → aparece no prontuário como "Agendada" e o lembrete vira "Agendada para DD/MM". Permite reagendar e cancelar.

Jornada 5 – Segundo pet: seletor de pet no topo → "Adicionar outro pet" → mesmo onboarding (sem a tela de consentimento) → novo pet selecionado. Trocar de pet mantém a aba atual e troca todos os dados exibidos.

==================================================
TELAS E NAVEGAÇÃO
==================================================
Layout: coluna única de no máximo 430px, centralizada no desktop, com fundo da página em #F6EEF6 fora da coluna. Margem lateral de 16px.

Depois do onboarding, há uma barra de navegação inferior fixa com 4 abas (ícone + rótulo): Início (House), Prontuário (ClipboardList), Compras (ShoppingBag), Pet (PawPrint). A aba ativa fica em #6B4C9A com fundo #EFE7F7.

Header fixo em todas as abas: à esquerda, o seletor de pet (avatar redondo + nome + ChevronDown) abre um bottom sheet com a lista de pets (PetCard compacto) e o botão "Adicionar outro pet"; à direita, um ícone Bell com contador de lembretes atrasados ou vencendo, que abre a Central de lembretes.

T01 BOAS-VINDAS
- Logo (use o texto "AuCuidado" em Fredoka 700 #6B4C9A como provisório até eu subir a imagem) + overline "CUIDADO PARA PETS".
- Ilustração simples de um gato e um cachorro brincando, em formas chapadas rosa, céu e lilás (pode ser SVG simples).
- Título: "O AuCuidado conhece o seu pet". Texto: "Vacinas, consultas e ração do seu pet organizadas num só lugar, com orientações feitas para ele."
- Botão primário: "Cadastrar meu pet". Se houver rascunho: botão primário "Continuar o cadastro do [nome]" e fantasma "Começar de novo".
- Rodapé em caption: "Protótipo de demonstração. Os dados ficam só neste navegador."

T02 CONSENTIMENTO
- Título: "Antes de começar".
- Texto: "Para indicar cuidados e produtos certos para o seu pet, o AuCuidado usa a espécie, a raça, a idade, o peso e a saúde dele. Nada é compartilhado com lojas ou clínicas sem você pedir."
- Botão primário "Concordo e continuar". Fantasma "Agora não": mostra o texto "Sem o perfil do pet, não conseguimos personalizar as orientações. Você pode voltar quando quiser." e volta.

T03 ONBOARDING (barra de progresso "Passo X de 5", botão "Voltar" no topo, botão primário "Continuar" fixo no rodapé, desabilitado até o passo ser válido, com texto curto dizendo o que falta)
- Passo 1 – "Seu pet é cão ou gato?": dois cards grandes selecionáveis (Dog / Cat).
- Passo 2 – "Como ele se chama?": input "Nome do pet", ajuda "Como você chama o pet no dia a dia." A partir daqui, os títulos usam o nome ("Qual a raça do Thor?").
- Passo 3 – "Qual a raça do [nome]?": busca com lista por espécie (cão: SRD, Golden retriever, Labrador, Shih-tzu, Yorkshire, Poodle, Bulldog francês, Pinscher, Border collie, Pastor alemão, Spitz alemão, Dachshund; gato: SRD, Persa, Siamês, Maine coon, Angorá, Ragdoll, British shorthair, Sphynx). Primeira opção sempre "Sem raça definida (SRD)".
- Passo 4 – "Idade e peso do [nome]": idade em dois campos (anos, meses) e peso em kg com vírgula. Ajuda: "Use vírgula para decimais, ex.: 12,5."
- Passo 5 (opcional, com botão fantasma "Pular") – "Nas compras do [nome], o que pesa mais para você?": três opções – "Economia" (o menor preço por kg primeiro), "Equilíbrio" (preço e qualidade), "Qualidade" (os mais bem avaliados primeiro). Padrão: Equilíbrio.
Salvar rascunho no localStorage a cada campo alterado.

T04 PERFIL PRONTO
- Título display: "Perfil do [nome] pronto!" (o único "!" da tela).
- PetCard do pet com tags de fase de vida e porte.
- Seção "Primeiros cuidados para o [nome]": 3 cards de orientação, cada um com título, uma frase de orientação e a linha "Por quê:" explicando com base no perfil. Exemplos: cão idoso → "Check-up a cada 6 meses. Por quê: a partir dos 7 anos, o Thor entra na fase idosa, quando problemas aparecem mais cedo."; golden adulto → "Cuide do peso da Mel. Por quê: goldens têm tendência a ganhar peso e a ter problemas nas articulações."; gato → "Ofereça água fresca em mais de um lugar. Por quê: gatos bebem pouca água."
- Caption: "Conteúdo ilustrativo. Converse com o veterinário do [nome]."
- Botão primário "Ir para o início". Fantasma: "Completar o histórico de saúde depois".

T05 INÍCIO
- PetCard do pet selecionado (avatar com inicial, nome, "Raça · idade · peso", até 2 tags: fase de vida e estado de saúde, ex. "Vacinas em dia" ou "1 vacina atrasada").
- "Próximo cuidado": o lembrete mais urgente (componente Reminder) com a ação dele.
- Atalhos visíveis em grade 3 colunas (ícone + texto): "Registrar vacina", "Minha recompra", "Agendar".
- "Lembretes do [nome]": até 3 lembretes + link "Ver todos".
- "Dica para o [nome]": uma orientação personalizada com o "Por quê".
- Estado sem lembretes: "Tudo em dia com o [nome]" com ícone de check.

T06 PRONTUÁRIO
- Título "Prontuário do [nome]". Chips de filtro (button com aria-pressed): Todos, Vacinas, Consultas, Exames, Remédios.
- Linha do tempo agrupada por mês/ano ("Novembro de 2026"), do mais recente para o mais antigo. Cada item: ícone do tipo (Syringe, Stethoscope, FlaskConical, Pill), título, data DD/MM/AAAA, local e, se houver, "Próxima: DD/MM/AAAA". Agendamentos futuros aparecem no topo, numa seção "Agendado".
- Botão primário flutuante/rodapé "Registrar" → abre escolha do tipo.
- Estado vazio por filtro: "Nenhum exame registrado para o [nome] ainda." + botão secundário "Registrar exame".

T07 REGISTRAR / EDITAR REGISTRO
- Campos por tipo:
  Vacina: vacina (select com as vacinas da espécie + "Outra"), data da aplicação*, próxima dose (sugerida automaticamente: +1 ano, editável), local ou veterinário, observações.
  Consulta: motivo*, data*, veterinário ou clínica, observações, retorno (data opcional).
  Exame: nome do exame*, data*, local, resultado resumido (texto).
  Remédio: nome*, dose*, frequência* (ex.: 1 vez ao dia), início*, fim (opcional), observações.
- Rótulo sempre visível; obrigatórios com "*" e texto "Obrigatório" no erro.
- Botão primário "Salvar [tipo]". Fantasma "Cancelar".
- Rascunho salvo automaticamente; ao reabrir: "Você tem um registro não salvo. Continuar?"
- Ao salvar: toast "Vacina registrada no prontuário do [nome]" e volta ao prontuário.

T08 DETALHE DO REGISTRO
- Todos os campos; botões "Editar" (secundário) e "Excluir" (fantasma, texto #B4400F).
- Excluir: remove e mostra um toast "Registro excluído" com o botão "Desfazer" por 5 segundos. Desfazer restaura no mesmo lugar.

T09 COMPRAS
- Seção "Recompra do [nome]": se ativa, card com produto, loja, quantidade, valor, "Próximo pedido em DD/MM" e status (tag accent "Recompra ativa"); botões "Gerenciar" e, se houver aviso pendente, "Revisar recompra". Se não ativa: Reminder da ração ("Acaba em cerca de X dias") com botão accent "Ver ofertas" e o texto "Ative a recompra e o AuCuidado avisa antes de a ração acabar."
- Seção "Recomendados para o [nome]": cards de produto (nome, categoria, foto placeholder em bloco pastel com ícone, "a partir de R$ 0,00", linha "Por que para o [nome]: ..."). Categorias: Ração, Antipulgas e carrapatos, Vermífugo, Petiscos, Higiene.
- Seção "Histórico de pedidos" (simulado).

T10 OFERTAS DO PRODUTO
- Cabeçalho do produto + "Por que para o [nome]".
- Ordenação (chips): "Menor preço por kg", "Entrega mais rápida", "Mais bem avaliadas". A ordenação padrão segue a preferência de compra.
- 3 cards de loja fictícia com a tag "Loja fictícia": nome da loja, preço, preço por kg em destaque ("R$ 6,26/kg"), frete ("Frete grátis" ou "R$ 9,90"), prazo ("Chega em 2 dias"), avaliação (4,6 com ícone Star). Loja sem estoque aparece desabilitada com o texto "Sem estoque agora".
- Preferência Economia: mostrar "Economiza R$ X por mês em relação à opção mais cara". Preferência Qualidade: destacar avaliação e "Indicada para [raça/fase]".
- Em cada card: botão accent "Escolher".

T11 CONFIGURAR RECOMPRA
- Resumo: produto, loja, quantidade (stepper 1–5), frete, valor total, "O pacote dura cerca de X dias para o [nome]", "Próximo pedido em DD/MM", pagamento "Cartão final 4242 (demonstração)".
- Texto de transparência: "Vamos te avisar 3 dias antes de cada pedido. Você pode confirmar, adiar, alterar ou cancelar quando quiser."
- Botão accent "Ativar recompra" e secundário "Comprar só desta vez".
- Sucesso: "Recompra ativa. Próximo aviso em DD/MM."

T12 AVISO DE RECOMPRA (bottom sheet ou tela)
- Título: "A ração do [nome] acaba em cerca de 5 dias".
- Resumo: produto, quantidade, loja, valor total R$, data do pedido.
- Ações: accent "Confirmar recompra"; secundário "Adiar" (abre opções 3, 7, 14 dias e mostra a nova data); secundário "Alterar" (vai para T10); fantasma "Cancelar recompra" (diálogo: "Cancelar a recompra da ração do [nome]? Você pode ativar de novo quando quiser." com "Sim, cancelar" e "Manter recompra").
- Após confirmar: "Pedido confirmado. Chega em DD/MM."

T13 AGENDAR (fluxo em etapas)
- Etapa 1, "Onde?": 3 clínicas fictícias com tag "Clínica fictícia": nome, bairro, distância ("1,2 km"), preço da consulta, avaliação.
- Etapa 2, "Quando?": seletor horizontal dos próximos 14 dias + grade de horários das 8h às 18h a cada 30 min; horários ocupados desabilitados. Se o dia não tem horário: "Sem horários neste dia. O próximo livre é DD/MM às HHhMM."
- Etapa 3, "Revisar": pet, motivo, clínica, data e hora. Botão primário "Confirmar agendamento".
- Sucesso: "Agendado: V10 do Thor em 12/11 às 9h30, na [clínica]." Botões "Ver no prontuário" e "Voltar ao início".
- Agendamento existente: "Reagendar" e "Cancelar agendamento" (com confirmação).

T14 PET (perfil completo)
- PetCard grande, dados (espécie, raça, idade, peso, castrado sim/não), fase de vida e porte com explicação ("Fase idosa: cães a partir de 7 anos").
- "Condições de saúde" (chips multiseleção): Nenhuma, Sobrepeso, Alergia alimentar, Pele sensível, Problema renal, Problema cardíaco, Problema nas articulações.
- "Orientações para o [nome]": lista de orientações com "Por quê".
- Botão secundário "Editar perfil" (mesmas validações do onboarding). Editar recalcula fase de vida, orientações, recomendações e previsão de ração.
- Preferência de compra editável.
- Link "Sobre esta demo".

T15 CENTRAL DE LEMBRETES
- Filtro: "Todos os pets" ou o pet selecionado.
- Grupos: "Atrasados", "Vencendo", "Em dia". Cada lembrete com nome do pet, ação ("Agendar", "Registrar", "Recomprar").

T16 SOBRE ESTA DEMO
- Texto: "Este é um protótipo. Lojas, clínicas, preços e o histórico de saúde são fictícios e ficam só neste navegador."
- Botões: "Simular aviso de recompra" (abre T12 para o pet selecionado, se houver recompra ativa; se não houver, explica que é preciso ativar uma recompra antes), "Recomeçar demo" (diálogo de confirmação, apaga o localStorage e volta para T01).

==================================================
REGRAS DE NEGÓCIO
==================================================
(Valores ilustrativos, não são orientação veterinária.)

Fase de vida:
- Cão: Filhote < 12 meses (raças Golden retriever, Labrador, Pastor alemão, Border collie: < 18 meses); Adulto até 6 anos; Idoso a partir de 7 anos.
- Gato: Filhote < 12 meses; Adulto até 9 anos; Idoso a partir de 10 anos.
Porte do cão pelo peso: Pequeno < 10 kg; Médio 10 a 25 kg; Grande > 25 kg.

Validações (mensagens dizem o que houve e como corrigir, sem culpar):
- Nome obrigatório, até 30 caracteres.
- Idade: anos 0–30, meses 0–11, pelo menos um maior que zero.
- Peso com vírgula: cão 0,5 a 90 kg; gato 0,3 a 15 kg. Ex. de erro: "Confira o peso: 250 kg está acima do esperado para um cão. Use vírgula para decimais, ex.: 12,5."
- Data de aplicação ou realização não pode ser futura: "Confira a data: a vacina não pode ter sido aplicada no futuro. Para marcar uma data futura, use Agendar."
- Próxima dose não pode ser anterior à aplicação.
- Use aria-invalid="true" e aria-describedby para a mensagem de erro.

Histórico simulado gerado após o cadastro:
- Cão: V10 e Antirrábica (reforço anual). Gato: V4 e Antirrábica (anuais). Filhote: doses conforme idade.
- Gere datas de modo que haja pelo menos 1 lembrete "Em dia" e 1 "Vencendo" ou "Atrasado" (ex.: Antirrábica em dia até 03/2027; V10 atrasada há 4 dias).
- 1 consulta passada há cerca de 5 meses ("Consulta de rotina").
- Ração atual compatível com espécie, porte e fase, com pacote entre 60% e 80% consumido.

Previsão de ração:
- Consumo diário (g): cão adulto = peso × 15; cão filhote = peso × 25; cão idoso = peso × 12; gato adulto/idoso = peso × 12; gato filhote = peso × 20.
- Dias restantes = gramas restantes ÷ consumo diário (arredondar para baixo).
- Estado: "Em dia" > 7 dias; "Vencendo" ≤ 7 dias ("Acaba em cerca de X dias"); "Atrasado" quando zerou ("Acabou há X dias").

Estados de lembrete (sempre ícone + palavra, nunca só cor):
- Em dia: ícone Check, cor #2E7D5B, texto "Em dia · próxima em MM/AAAA".
- Vencendo: ícone Clock, cor #8A5A00, texto "Vence em X dias".
- Atrasado: ícone AlertCircle, cor #B4400F, texto "Atrasada há X dias".
- Ração e produtos usam botão accent "Recomprar"; saúde usa botão secundário "Agendar" ou "Registrar".

Recompra:
- Data do pedido = data em que a ração acaba − prazo de entrega da loja − 2 dias.
- Aviso 3 dias antes da data do pedido; se o tutor não responder, o pedido segue na data avisada (simulado), e o card mostra isso com clareza.
- Adiar: +3, +7 ou +14 dias. Alterar: produto, quantidade ou loja. Cancelar: sempre com confirmação e reversível ("Ativar de novo").
- Valor total = preço × quantidade + frete. Preço por kg = preço ÷ peso da embalagem.

Recomendações:
- Só produtos compatíveis com espécie, porte e fase de vida do pet.
- Condição de saúde marcada prioriza produtos marcados para ela (ex.: Pele sensível → ração hipoalergênica; Sobrepeso → ração light). Nunca recomendar procedimento médico ou remédio de prescrição.
- Toda recomendação mostra "Por que para o [nome]: [motivo de uma frase]".
- Preferência: Economia = ordenar por menor preço por kg; Qualidade = maior avaliação; Equilíbrio = nota combinada (50% preço por kg normalizado, 50% avaliação).

Agendamento: próximos 14 dias, 8h às 18h a cada 30 min, cerca de 30% dos horários ocupados de forma aleatória e estável por clínica e dia.

Notificações: no máximo 1 banner por sessão dentro do app (prioridade: aviso de recompra > lembrete atrasado), dispensável.

Linguagem (obrigatório em todo texto):
- Chamar o pet pelo nome ("A V10 do Thor"), nunca "seu pet" quando o nome é conhecido. Concordar o artigo com o nome (o Thor / a Mel): pergunte o sexo do pet no passo 2 com dois botões "Macho" e "Fêmea" e use para "o/a", "dele/dela".
- Tratar o tutor por "você". Usar "tutor", nunca "dono"; "recompra", nunca "assinatura"; "lembrete", nunca "alerta"; "prontuário", nunca "ficha".
- Atraso sem culpa: "A V10 do Thor está atrasada há 4 dias. Quer agendar agora?" Nunca "Você esqueceu!".
- Nunca diagnosticar; em sinal de risco, orientar procurar um veterinário. Nunca usar medo para vender.
- No máximo um "!" por tela, só em celebração. Sem reticências. Sem emoji na interface. Títulos em frase normal, nunca caixa alta (exceto overline).
- Números no padrão brasileiro: 18,4 kg · R$ 89,90 · 07/11/2026 · 14h30. Idade como "7 anos" ou "7 meses".

==================================================
DADOS E INTEGRAÇÕES
==================================================
Nenhuma integração real. Persistir tudo no localStorage com uma chave única (ex.: "aucuidado-demo-v1"). Catálogos fictícios ficam em um arquivo de seed (src/data/seed.ts), com a tag "Loja fictícia" / "Clínica fictícia" sempre visível na interface.

Entidades:
- Tutor: preferenciaCompra ("economia" | "equilibrio" | "qualidade"), consentimentoEm (data), cartaoFinal "4242".
- Pet: id, nome, sexo, especie ("cao" | "gato"), raca, idadeAnos, idadeMeses, pesoKg, castrado, condicoes[], faseVida (calculada), porte (calculado).
- Registro: id, petId, tipo ("vacina" | "consulta" | "exame" | "remedio"), titulo, data, proximaData?, local?, observacoes?, dose?, frequencia?, fim?.
- Produto: id, nome, categoria, especie, portes[], fases[], condicoes[], pesoEmbalagemKg.
- Oferta: id, produtoId, loja, preco, frete, prazoDias, avaliacao, emEstoque.
- Recompra: id, petId, ofertaId, quantidade, dataPedido, status ("ativa" | "desativada"), historico[].
- Clinica: id, nome, bairro, distanciaKm, precoConsulta, avaliacao.
- Agendamento: id, petId, clinicaId, motivo, dataHora, status ("agendado" | "cancelado").

Seed: crie de 8 a 12 produtos fictícios (nomes genéricos, sem marcas reais, ex.: "Ração Adulto Porte Grande 15 kg", "Ração Gato Castrado 3 kg", "Antipulgas Cão 10–25 kg", "Ração Light Porte Médio 10,1 kg", "Ração Hipoalergênica Adulto 10 kg"), cada um com 3 ofertas das lojas fictícias "Lojinha do Bairro", "PetMais Online" e "Agropecuária Boa Vista", com preços coerentes entre R$ 60 e R$ 400. Clínicas fictícias: "Clínica Veterinária Bem-Estar", "Hospital Vet Pata Amiga", "Consultório Vet do Bairro".

==================================================
DESIGN E EXPERIÊNCIA (manual de marca AuCuidado)
==================================================
Princípios: o pet é o centro; calma, não urgência; cor na forma, clareza no texto (pastéis só em blocos, ilustrações e fundos; texto sempre escuro sobre claro); clareza antes de decoração em informação de saúde.

Fontes (Google Fonts): Fredoka 600/700 para títulos; Nunito Sans 400/600/700 para texto.
Escala: display-xl 40/44 Fredoka 700 (no máximo 1 por tela); display-lg 32/36 700; title 22/28 600; subtitle 17/24 600; overline 12/16 600, caixa alta, letter-spacing 0.1em; body-lg 17/26 (orientações de cuidado, linhas de até ~65 caracteres); body 15/22; body-strong 15/22 700; caption 13/18.

Cores (defina como CSS variables e use no Tailwind; não escreva hex soltos nos componentes):
--brand-rosa #F49CB8; --brand-ceu #8DD1F5; --brand-lilas #C4A8DC; --brand-uva #7B5DA8; --brand-pink #E4508C; --brand-branco #FCFCFC; --brand-tinta #33254A;
--surface-100 #FDFAFC (fundo de tela); --surface-200 #F6EEF6 (faixas); --surface-raised #FFFFFF (cards e campos); --line #EADFEA; --line-strong #9A8AA8;
--ink #33254A (texto); --ink-muted #6A5A80 (apoio);
--primary #6B4C9A, --on-primary #FFFFFF, --primary-soft #EFE7F7 (ação principal);
--accent #C2306E, --on-accent #FFFFFF, --accent-soft #FDEDF3 (SÓ compra, recompra e novidade);
--focus #6B4C9A; --success #2E7D5B; --warning #8A5A00; --danger #B4400F; --info #2B6F96.
Proibido: pastel como cor de texto sobre branco; pastel sobre pastel; branco sobre pastel (use #33254A); pink #E4508C como texto pequeno.

Forma: grade de 4px (4, 8, 12, 16, 24, 32, 48). Raios: 10px campos, 16px botões, 24px cards, pílula em tags e avatares. Uma única sombra: 0 1px 2px rgba(51,37,74,0.06), 0 6px 16px rgba(51,37,74,0.07). Alvos de toque de no mínimo 48px.

Componentes:
- Button: primário (#6B4C9A, 1 por tela), secundário (fundo #EFE7F7, texto #6B4C9A), accent (#C2306E, só compra/recompra), fantasma (sem fundo, texto #6B4C9A). Altura 48px; versão sm 36px dentro de cards; versão block no rodapé. Rótulo sempre um verbo ("Salvar perfil", "Ativar recompra"), nunca "OK". Desabilitado: fundo #F6EEF6, texto #6A5A80, e explicar por que está indisponível.
- Input: rótulo visível acima (placeholder não substitui rótulo), texto de ajuda abaixo com o formato esperado, borda #9A8AA8, erro com borda e texto #B4400F + ícone.
- Tag: pílula; neutra (atributos do pet: "Cão", "Golden retriever", "Adulto"), primary com check ("Vacinas em dia"), accent ("Recompra ativa"). Tags não são clicáveis; filtros são chips com aria-pressed.
- PetCard: avatar (sem foto: inicial em #33254A sobre #C4A8DC), nome, "Raça · idade · peso" (ex.: "Golden retriever · 4 anos · 31,2 kg"), até 2 tags (fase de vida e estado de saúde). O card inteiro é um único link.
- Reminder: ícone em círculo com a cor do estado, título, prazo em linguagem natural e ação à direita.
- Toast na base, acima da navegação, com ação opcional ("Desfazer").
- Bottom sheet para seletor de pet, aviso de recompra e opções de adiar.

Ícones: lucide-react, traço 2px, 20px (16px em tags), cor herdada do texto. Sem emoji como ícone.
Ilustrações: formas chapadas em rosa, céu e lilás, rostinhos simples em #7B5DA8, sem contorno nem gradiente; pets sempre brincando ou relaxados.
Fotos de produto: use blocos pastel com ícone (sem imagens externas).

Acessibilidade: contraste mínimo 4,5:1; anel de foco 2px #6B4C9A com offset 2px; estado nunca só por cor; botões e chips com rótulos acessíveis; ordem de foco lógica; diálogos com foco preso e fechamento por Esc.

Responsividade: projetado para 360–430px; no desktop, coluna central de 430px com a moldura do app.

Estados obrigatórios: vazio (com texto e ação), erro de validação (por campo), carregamento simulado (skeleton de até 600 ms nas ações de compra e agendamento), sucesso (toast ou tela de confirmação).

==================================================
CRITÉRIOS DE ACEITE
==================================================
[ ] Do primeiro acesso à home, o cadastro tem no máximo 5 passos e pede só espécie, nome (com sexo), raça, idade e peso; a preferência de compra pode ser pulada.
[ ] Recarregar a página no meio do onboarding ou de um registro não perde os dados e oferece continuar.
[ ] Depois do cadastro, aparecem 3 orientações com o nome do pet, a fase de vida e a linha "Por quê".
[ ] Peso 250 para cão e data de vacina no futuro mostram as mensagens de erro especificadas e impedem salvar.
[ ] Dá para cadastrar um segundo pet e alternar no seletor; a aba atual se mantém e todos os dados mudam para o pet escolhido.
[ ] "Registrar vacina" a partir da home leva no máximo 5 toques até o registro aparecer no topo do prontuário, e o lembrete correspondente vira "Em dia".
[ ] Excluir um registro mostra "Desfazer" por 5 segundos e desfazer restaura o registro.
[ ] O prontuário está em ordem cronológica, agrupado por mês, com filtros por tipo e estados vazios.
[ ] Cada lembrete mostra o estado em ícone + palavra e tem uma ação de um toque.
[ ] "Ver ofertas" mostra 3 lojas fictícias com preço, preço por kg, frete, prazo e avaliação; a ordem padrão segue a preferência de compra.
[ ] Ativar a recompra mostra antes produto, quantidade, loja, valor total, data do próximo pedido e o texto de transparência.
[ ] "Simular aviso de recompra" abre o aviso com Confirmar, Adiar (3/7/14 dias), Alterar e Cancelar; cancelar pede confirmação e permite "Ativar de novo".
[ ] O agendamento permite escolher clínica, data e horário, confirma com a frase especificada e aparece no prontuário e no lembrete.
[ ] Toda recomendação de produto tem "Por que para o [nome]".
[ ] Nenhum texto diagnostica, culpa o tutor ou usa medo para vender; nenhum emoji na interface; números no padrão brasileiro.
[ ] Botão accent (#C2306E) aparece só em ações de compra ou recompra; no máximo 1 botão primário por tela.
[ ] "Recomeçar demo" apaga tudo e volta à tela de boas-vindas.
[ ] Lojas e clínicas sempre aparecem com a tag "fictícia".

==================================================
IMPLEMENTAÇÃO E LIMITES
==================================================
Ordem sugerida:
1. Tokens (CSS variables + tema Tailwind), fontes e componentes base (Button, Input, Tag, PetCard, Reminder, Toast, BottomSheet).
2. Store com persistência em localStorage (Zustand ou Context) e seed de produtos, ofertas e clínicas.
3. Funções puras de regra: faseVida, porte, previsaoRacao, estadoLembrete, dataPedidoRecompra, ordenarOfertas, gerarHistoricoSimulado, gerarOrientacoes.
4. Boas-vindas, consentimento, onboarding e perfil pronto.
5. Shell com header (seletor de pet + lembretes) e navegação inferior; Início.
6. Prontuário completo (CRUD + desfazer + rascunho).
7. Compras, ofertas, configurar recompra e aviso de recompra.
8. Agendamento.
9. Perfil do pet, central de lembretes e "Sobre esta demo".
10. Revisão de textos (linguagem), acessibilidade e estados vazios.

Limites:
- Não crie integração, API ou backend; não peça chaves.
- Não use nomes de marcas reais de ração, remédio, loja ou clínica.
- Os conteúdos de saúde são ilustrativos; mostre "Conteúdo ilustrativo. Converse com o veterinário do [nome]." nas orientações.
- Não crie funcionalidades da lista "NÃO CRIE".
```
