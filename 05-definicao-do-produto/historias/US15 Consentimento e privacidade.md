---
dependencies:["US15 Consentimento e privacidade.teste.md", "US15 Consentimento e privacidade.grillme.md"]
---

# 🚀 [Privacidade] Consentimento e privacidade *(MVP)*

**Eu, como** tutor,
**quero** entender como meus dados e os do meu pet são usados e escolher o que autorizo,
**para que** eu use o app com confiança e possa mudar de ideia quando quiser.

> Origem: RM02, RM03, RM05 do [PRD v2](../08-aucuidado-prd-v2.md) · one-pager "Segurança e privacidade (LGPD)" · épico 5 do mapa do produto
> Relacionadas: [US01](US01%20Cadastrar%20o%20pet%20com%20o%20essencial.md) (consentimento inicial) · [US12](US12%20Achar%20atendimento%20publico.md) (localização) · US16 (exportar e excluir) · US18 (parceiros)
> Grill-me: [US15 Consentimento e privacidade.grillme.md](US15%20Consentimento%20e%20privacidade.grillme.md) · Testes: [US15 Consentimento e privacidade.teste.md](US15%20Consentimento%20e%20privacidade.teste.md)

---

### 1. 💼 Contexto de Negócio (O Porquê)

O AuCuidado vive de dados: perfil e saúde do pet, compras e, no futuro, análises para parceiros. Sem confiança, o tutor não preenche o perfil, e a personalização não funciona. A LGPD exige consentimento claro, finalidade explicada, opção de recusar e de revogar. Separar o consentimento por tipo de uso deixa o tutor no controle sem travar o uso básico do app.

### 🎨 Protótipo

Não há Figma. O protótipo de 28/11 tem só a tela de consentimento inicial ("Antes de começar…"): 🔗 [AuCuidado, Design de app mobile](https://claude.ai/artifact/RJKiLKW8tDW8hac6xFnNFU). Política, termos e tela de Privacidade são novos.

---

### 2. 🖥️ Fluxo de Funcionamento (O Quê)

*   **Acesso**: consentimento inicial (US01); Pet › Minha conta › **Privacidade**; links "Política de privacidade" e "Termos de uso" no consentimento, na criação de conta e em Minha conta.
*   **Perfil**: tutor.
*   **Comportamento passo a passo**:
    *   *Passo 1*: No consentimento inicial, o tutor aceita o **uso dos dados do pet para personalizar** (obrigatório para usar o app) e vê os links da política e dos termos.
    *   *Passo 2*: Os demais usos são pedidos **no momento em que fazem sentido**, cada um com explicação curta: localização (ao abrir Atendimento público ou Agendar), compartilhar com parceiro (na primeira compra ou agendamento com aquele parceiro), comunicações e ofertas (opcional, desligado por padrão).
    *   *Passo 3*: Em **Privacidade**, o tutor vê cada consentimento, com data, e liga ou desliga.
    *   *Passo 4*: Quando a política ou os termos mudam, o app mostra o que mudou e pede novo aceite.

---

### 3. 📊 Campos e Dados Envolvidos (Os Dados)

| Consentimento | Obrigatório? | Padrão | Quando é pedido |
|---|---|---|---|
| Dados do pet para personalizar | Sim | — | Consentimento inicial |
| Localização | Não | Desligado | Atendimento público, Agendar |
| Compartilhar dados com parceiro (por parceiro) | Não, mas necessário para comprar ou agendar com ele | Desligado | Primeira compra ou agendamento com o parceiro |
| Comunicações e ofertas | Não | Desligado | Minha conta › Privacidade |
| Uso anonimizado para análises | Não | Desligado | Minha conta › Privacidade |

*   **Registro de cada consentimento**: tipo, versão da política, data e hora, situação (aceito ou revogado).

---

### 4. 🛑 Regras de Negócio e Restrições (Os Limites)

*   **RN01**: Política de privacidade e termos de uso ficam acessíveis em todas as telas de consentimento e em Minha conta.
*   **RN02**: Cada consentimento é registrado com tipo, versão, data e hora.
*   **RN03**: Só o consentimento de dados do pet é obrigatório. Os outros são opcionais, separados e começam desligados.
*   **RN04**: Cada consentimento é pedido no momento em que é necessário, com uma explicação de uma frase sobre para que serve.
*   **RN05**: Revogar é tão fácil quanto aceitar: um toque em Privacidade. O efeito é imediato.
*   **RN06**: Efeitos da revogação: localização → o app pede CEP; parceiro → não dá para comprar ou agendar com ele até autorizar de novo, e o parceiro deixa de receber dados novos; comunicações → param; análises → os dados do tutor saem das próximas análises.
*   **RN07**: Revogar o consentimento de dados do pet equivale a encerrar o uso do app e leva à exclusão da conta (US16), com explicação e confirmação.
*   **RN08**: Mudança na política ou nos termos pede novo aceite, com resumo do que mudou. Sem aceite, o tutor só consegue exportar ou excluir os dados.
*   **RN09**: Dados de saúde do pet são tratados como sensíveis: criptografados em trânsito e em repouso; análises usam só dados anonimizados (RM05).

---

### 5. 🚨 Cenários de Erro e Exceções

*   **Pedido de localização**: *"Para mostrar serviços perto de você, o AuCuidado usa sua localização só nesta busca."* com "Permitir" e "Usar meu CEP".
*   **Pedido de parceiro**: *"Para concluir, a [loja] precisa do seu nome, endereço e dos dados do pedido [do/da] [nome]."* com "Autorizar" e "Voltar".
*   **Revogar dados do pet**: *"Sem os dados [do/da] [nome], o AuCuidado não funciona. Para parar de usar, você pode excluir sua conta."* com "Excluir conta" e "Voltar".
*   **Política nova**: *"Atualizamos nossa política de privacidade. Veja o que mudou."* com "Ver mudanças" e "Aceitar".

---

### 🧪 6. Critérios de Aceite (BDD - Gherkin)

#### Cenário 1: Consentimentos opcionais desligados
*   **Dado** uma conta nova.
*   **Quando** o tutor abre Privacidade.
*   **Então** vê só o consentimento de dados do pet ativo, com data, e os outros desligados.

#### Cenário 2: Revogar parceiro
*   **Dado** o tutor autorizou a PetMais Online.
*   **Quando** desliga essa autorização em Privacidade.
*   **Então** a PetMais Online não recebe mais dados, e uma nova compra com ela pede autorização de novo.

#### Cenário 3: Política nova
*   **Dado** uma nova versão da política.
*   **Quando** o tutor abre o app.
*   **Então** vê o resumo das mudanças e só continua usando depois de aceitar.

---

## 📎 Arquivos que acompanham a história
- [US15 Consentimento e privacidade.grillme.md](US15%20Consentimento%20e%20privacidade.grillme.md)
- [US15 Consentimento e privacidade.teste.md](US15%20Consentimento%20e%20privacidade.teste.md)
