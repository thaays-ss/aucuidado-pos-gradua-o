> Projeto G2 · Produto: **AuCuidado**

# Histórias de usuário

Base: [PRD v2](../08-aucuidado-prd-v2.md). Cada história tem 3 arquivos: a história, o grill-me e os testes. Criadas com o `/story`, adaptado para o AuCuidado (perfil único: tutor, no plano Grátis ou Plus; protótipo no artifact, sem Figma; sem cards no GitHub).

**Status:**
- ✅ **Aprovada**: decisões tomadas pela PM em formulário (US01 a US04).
- ✅ **Aprovada (US05 a US20)**: decisões propostas pelo agente e aceitas pela PM em 04/12/2026. Ficam em aberto só as pendências externas abaixo.

| # | História | Origem | Escopo | Status |
|---|---|---|---|---|
| US01 | [Cadastrar o pet com o essencial](US01%20Cadastrar%20o%20pet%20com%20o%20essencial.md) | HU01 | Protótipo | ✅ Aprovada |
| US02 | [Alternar entre vários pets](US02%20Alternar%20entre%20varios%20pets.md) | HU02 | Protótipo + MVP | ✅ Aprovada |
| US03 | [Ver o histórico de saúde em um só lugar](US03%20Ver%20o%20historico%20de%20saude.md) | HU03 | Protótipo + MVP | ✅ Aprovada |
| US04 | [Registrar uma vacina em poucos toques](US04%20Registrar%20uma%20vacina.md) | HU04 | Protótipo + MVP | ✅ Aprovada |
| US05 | [Desfazer uma exclusão](US05%20Desfazer%20uma%20exclusao.md) | HU10 | Protótipo | ✅ Aprovada |
| US06 | [Agendar a vacina atrasada pelo lembrete](US06%20Agendar%20a%20vacina%20pelo%20lembrete.md) | HU09 | Protótipo + MVP | ✅ Aprovada |
| US07 | [Ser avisado antes de a ração acabar](US07%20Aviso%20antes%20da%20racao%20acabar.md) | HU06 | Protótipo | ✅ Aprovada |
| US08 | [Comparar o preço por kg entre lojas](US08%20Comparar%20o%20preco%20por%20kg.md) | HU05 | Protótipo + MVP | ✅ Aprovada |
| US09 | [Saber por que um produto foi recomendado](US09%20Motivo%20da%20recomendacao.md) | HU08 | Protótipo | ✅ Aprovada |
| US10 | [Confirmar, adiar, alterar ou cancelar a recompra](US10%20Controlar%20a%20recompra.md) | HU07 | Protótipo | ✅ Aprovada |
| US11 | [Recompra pausa sem resposta](US11%20Recompra%20pausa%20sem%20resposta.md) | HU12 | Protótipo + MVP | ✅ Aprovada |
| US12 | [Achar atendimento público](US12%20Achar%20atendimento%20publico.md) | HU11 | Protótipo + MVP | ✅ Aprovada |
| US13 | [Conhecer o Plus antes de pagar](US13%20Conhecer%20o%20Plus.md) | HU14 | Protótipo + MVP | ✅ Aprovada |
| US14 | [Entrar e gerenciar a conta](US14%20Entrar%20e%20gerenciar%20a%20conta.md) | RM01 | MVP | ✅ Aprovada |
| US15 | [Consentimento e privacidade](US15%20Consentimento%20e%20privacidade.md) | RM02, RM03, RM05 | MVP | ✅ Aprovada |
| US16 | [Exportar ou excluir meus dados](US16%20Exportar%20ou%20excluir%20meus%20dados.md) | HU13, RM04 | MVP | ✅ Aprovada |
| US17 | [Assinar e cancelar o Plus](US17%20Assinar%20e%20cancelar%20o%20Plus.md) | RM06, RM08 | MVP | ✅ Aprovada |
| US18 | [Pagar pedidos (checkout)](US18%20Pagar%20pedidos.md) | RM07, RM09, RM11 | MVP | ✅ Aprovada |
| US19 | [Receber notificações push](US19%20Receber%20notificacoes%20push.md) | RM12, RM15 | MVP | ✅ Aprovada |
| US20 | [Ave e peixe completos](US20%20Ave%20e%20peixe%20completos.md) | RM13 | MVP | ✅ Aprovada |

## Ajustes no protótipo que surgiram nas histórias

Além dos AJ01 a AJ05 do PRD v2:

| História | Ajuste |
|---|---|
| US01 | Botão "Completar depois" nos passos 5 a 8 |
| US01 | Raça opcional para ave, peixe e outros ("Não sei") |
| US01 | Avisos de nome repetido e de troca de espécie |
| US01 | Recusar o consentimento volta às Boas-vindas |
| US02 | Gerenciar pet: arquivar (com motivo) e excluir; lista "Pets arquivados" |
| US02 | Limite de 10 pets e contador de lembretes por pet na folha "Seus pets" |
| US03 | Lista dos últimos 12 meses com "Ver anos anteriores" |
| US03 | Lembrete de fim do tratamento e aviso "Converse com o veterinário" no detalhe do exame |
| US04 | Data da vacina com padrão "hoje" e série de filhote (3 doses com 21 dias) |
| US04 | Duplicidade só na mesma data; foto ilegível com "Tirar outra foto" e "Registrar à mão"; foto anexada |
| US06 | Bloqueio de agendamento duplicado; estado "Aconteceu? Registre a [vacina]" |
| US07 | Botão "Já comprei"; "Mista" usa metade do consumo; convite quando faltam dados da ração |
| US08 | Estado "todas as lojas sem estoque" com "Ver parecidas" |
| US09 | "Não serve para [nome]" e "Produtos dispensados" |
| US10 | Avisos de recompra existente e de ração trocada pelo perfil |
| US11 | Estado "Pausada" depois de 2 pedidos sem resposta (AJ04) |
| US12 | Fonte, data de atualização e filtros por tipo no Atendimento público |
| US13 | Paywall vira selo e folha informativa (AJ01) |

## Decisões que mais precisam de validação

| Tema | Onde | Por quê |
|---|---|---|
| Validação veterinária (vacinas de filhote, consumo de ração, cuidados de ave e peixe) | US04, US07, US20 | Saúde do pet; bloqueia o MVP |
| Modelo de receita: AuCuidado intermedia o pagamento ou a loja cobra direto | US18 | Muda a arquitetura e o contrato com parceiros |
| Recompra no Plus | US10, US13, US17 | Risco de travar a adesão (PRD v2, seção 15) |
| Revisão jurídica (LGPD, retenção de dados, arrependimento em assinatura) | US15, US16, US17 | Obrigação legal |
| Cobrança pela loja de aplicativos (Apple e Google) para o Plus | US17 | Custo e regras das lojas |
