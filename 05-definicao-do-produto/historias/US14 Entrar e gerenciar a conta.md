---
dependencies:["US14 Entrar e gerenciar a conta.teste.md", "US14 Entrar e gerenciar a conta.grillme.md"]
---

# 🚀 [Conta] Entrar e gerenciar a conta *(MVP)*

**Eu, como** tutor,
**quero** criar uma conta segura, entrar de qualquer celular e manter meus dados atualizados,
**para que** os dados do meu pet não se percam e só eu tenha acesso a eles.

> Origem: RM01 do [PRD v2](../08-aucuidado-prd-v2.md) · seção 6.3, item 1 · one-pager "Conta e pagamentos"
> Relacionadas: [US01](US01%20Cadastrar%20o%20pet%20com%20o%20essencial.md) (cadastro do pet) · US15 (consentimento) · US16 (excluir conta)
> Grill-me: [US14 Entrar e gerenciar a conta.grillme.md](US14%20Entrar%20e%20gerenciar%20a%20conta.grillme.md) · Testes: [US14 Entrar e gerenciar a conta.teste.md](US14%20Entrar%20e%20gerenciar%20a%20conta.teste.md)

---

### 1. 💼 Contexto de Negócio (O Porquê)

No protótipo, o login é simulado e os dados ficam só no navegador. No MVP, os dados de saúde do pet, os pedidos e os pagamentos precisam ficar numa conta real, protegida e recuperável. Pedir a conta cedo demais afasta o tutor, que ainda não viu valor. Por isso, a conta é criada logo depois do Perfil pronto, quando o tutor já recebeu as primeiras orientações e tem um motivo para guardar o perfil.

### 🎨 Protótipo

Não há Figma. No protótipo de 28/11 existem telas simuladas de login ("Já tenho conta. Entrar"), Dados cadastrais, Senha, Endereço de entrega e Sair da conta: 🔗 [AuCuidado, Design de app mobile](https://claude.ai/artifact/RJKiLKW8tDW8hac6xFnNFU). Cadastro real, dupla validação e recuperação de senha são novos.

---

### 2. 🖥️ Fluxo de Funcionamento (O Quê)

*   **Acesso**: Perfil pronto › "Salvar o perfil [do/da] [nome]"; Boas-vindas › "Já tenho conta. Entrar"; Pet › Minha conta.
*   **Perfil**: tutor.
*   **Comportamento passo a passo**:
    *   *Passo 1 (criar conta)*: Depois do Perfil pronto, o app pede **nome, e-mail e senha** para salvar o perfil. Um código de 6 dígitos é enviado ao e-mail para confirmar.
    *   *Passo 2 (entrar)*: E-mail e senha. Em um celular novo, o app pede o **código de verificação** enviado ao e-mail (dupla validação).
    *   *Passo 3 (esqueci a senha)*: O tutor informa o e-mail e recebe um link para criar nova senha.
    *   *Passo 4 (Minha conta)*: Dados cadastrais (nome, e-mail, celular), Senha, Endereço de entrega, Notificações (US19), Privacidade (US15), Plano (US17) e "Sair da conta".
    *   *Passo 5*: Trocar o e-mail exige confirmar o novo e-mail por código; trocar a senha exige a senha atual.

---

### 3. 📊 Campos e Dados Envolvidos (Os Dados)

*   **Nome** (obrigatório, até 60 caracteres).
*   **E-mail** (obrigatório, único, com @ e domínio).
*   **Senha** (obrigatória, mínimo de 8 caracteres, com letra e número).
*   **Celular** (opcional, DDD + número, 10 ou 11 dígitos).
*   **Endereço de entrega** (obrigatório só para comprar): CEP (8 dígitos, preenche rua, bairro, cidade e UF), número, complemento.
*   **Código de verificação** (6 dígitos, válido por 10 minutos).

---

### 4. 🛑 Regras de Negócio e Restrições (Os Limites)

*   **RN01**: A conta é pedida depois do Perfil pronto do primeiro pet. Até criar a conta, o rascunho e o perfil ficam só no celular.
*   **RN02**: O e-mail é único. A conta só fica ativa depois de confirmar o código enviado ao e-mail.
*   **RN03**: Senha com pelo menos 8 caracteres, incluindo letra e número.
*   **RN04**: Dupla validação: ao entrar em um celular novo, o app pede um código de 6 dígitos enviado ao e-mail, válido por 10 minutos.
*   **RN05**: Depois de 5 tentativas erradas de senha, o acesso fica bloqueado por 15 minutos, e o tutor recebe um e-mail de alerta.
*   **RN06**: O link de nova senha vale por 1 hora e só pode ser usado uma vez. Criar nova senha encerra as sessões nos outros celulares.
*   **RN07**: A mensagem de erro de login não diz se o e-mail existe ("E-mail ou senha incorretos").
*   **RN08**: O endereço de entrega só é obrigatório na hora de comprar (US18).
*   **RN09**: "Sair da conta" encerra a sessão no celular atual; os dados continuam na conta.
*   **RN10**: A sessão fica ativa por 30 dias sem uso; depois disso, o app pede para entrar de novo.

---

### 5. 🚨 Cenários de Erro e Exceções

*   **E-mail já cadastrado**: *"Este e-mail já tem uma conta. Entre ou recupere a senha."*
*   **Senha fraca**: *"Use pelo menos 8 caracteres, com letras e números."*
*   **Login errado**: *"E-mail ou senha incorretos."*
*   **Bloqueio**: *"Muitas tentativas. Tente de novo em 15 minutos ou recupere a senha."*
*   **Código errado ou vencido**: *"Código incorreto ou vencido. Peça um novo código."*
*   **Link de senha vencido**: *"Este link venceu. Peça um novo."*
*   **CEP não encontrado**: *"Não achamos esse CEP. Confira ou preencha o endereço à mão."*
*   **Celular inválido**: *"Confira o celular: use DDD e número, com 10 ou 11 dígitos."*

---

### 🧪 6. Critérios de Aceite (BDD - Gherkin)

#### Cenário 1: Criar conta depois do Perfil pronto
*   **Dado** o Perfil pronto do Thor.
*   **Quando** o tutor informa nome, e-mail e senha válidos e confirma o código do e-mail.
*   **Então** a conta fica ativa e o perfil do Thor fica salvo nela.

#### Cenário 2: Celular novo
*   **Dado** uma conta ativa.
*   **Quando** o tutor entra em outro celular com e-mail e senha corretos.
*   **Então** o app pede o código enviado ao e-mail e só libera o acesso depois do código correto.

#### Cenário 3: Bloqueio
*   **Dado** 5 tentativas com senha errada.
*   **Quando** o tutor tenta de novo.
*   **Então** vê *"Muitas tentativas. Tente de novo em 15 minutos…"* e recebe um e-mail de alerta.

#### Cenário 4: Esqueci a senha
*   **Dado** o link de nova senha recebido há 20 minutos.
*   **Quando** o tutor cria uma nova senha válida.
*   **Então** consegue entrar com ela, e as sessões em outros celulares são encerradas.

---

## 📎 Arquivos que acompanham a história
- [US14 Entrar e gerenciar a conta.grillme.md](US14%20Entrar%20e%20gerenciar%20a%20conta.grillme.md)
- [US14 Entrar e gerenciar a conta.teste.md](US14%20Entrar%20e%20gerenciar%20a%20conta.teste.md)
