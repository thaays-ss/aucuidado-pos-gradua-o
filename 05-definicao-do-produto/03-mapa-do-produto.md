> Projeto G2 · Personalização do relacionamento entre pet shops e tutores · Produto: **AuCuidado**

# Mapa do produto

Mapa mental com épicos e features, separado por tipo de usuário.

## 👤 AuCuidado: Cliente (tutor)

### 1. Acesso
- **Cadastro**
  - Pet: nome, raça, idade, microchip
  - Tutor: dados pessoais (nome, CPF, endereço) e senha
- Esqueci a senha
- LGPD
- Onboarding
- Dupla validação

### 2. Compras e assinatura
- **Vitrine hiperpersonalizada**
  - Sugestões pelo perfil de saúde do pet
  - Medicamentos e ração
- **Recorrência**
  - Assinatura de compras frequentes
  - Predição de churn
- **Pagamentos**
  - Histórico de transações

### 3. Saúde do pet (integração)
- **Carteira digital**
  - Histórico de vacinas e vermífugos
  - Consultas, exames e receitas
- **Alertas**
  - Campanhas de vacinação
  - Alertas de doses e retornos
- **Integrações (API)**
  - Parcerias com clínicas e laboratórios
  - Consentimento de compartilhamento

### 4. Motor inteligente
- **Recomendação**
  - Cruzamento de dados de saúde e compras
  - Predição de demanda
- **Dados**
  - Segmentação de usuários
  - Enriquecimento de dados
  - Relatórios e insights de comportamento

### 5. Segurança e privacidade (LGPD)
- **Consentimento**
  - Opt-in e opt-out claros para dados sensíveis
  - Termos de uso e política de privacidade visíveis
- **Direitos do usuário**
  - Exclusão de conta (direito ao esquecimento)
  - Acesso, correção e exportação de dados
  - Revogação de termos aceitos
- **Segurança**
  - Anonimização de informações sensíveis
  - Criptografia de ponta a ponta

## 🩺 AuCuidado: Médico (veterinário)

### 1. Acesso
- **Cadastro**
  - Pet: nome, raça, idade, microchip
- LGPD
- Esqueci a senha
- Onboarding
- Dupla validação

### 2. Segurança e privacidade (LGPD)
- Mesma estrutura do cliente: consentimento, direitos do usuário e segurança

## 🏢 AuCuidado: Empresas (venda)

> _Ainda não preenchido no board._

## Pontos de atenção para o grupo

- No board, o mapa do **Médico** está com o centro escrito "AuCuidado - cliente" (cópia do mapa do cliente). Ajustar para "AuCuidado - médico".
- O mapa do **Médico** só tem Acesso e Segurança. Falta o que ele **faz** no app, por exemplo: consultar a carteira digital do pet, registrar consultas e receitas, enviar alertas de retorno.
- **Empresas (venda)** está vazio. Pelo É/Não é, o app não vende diretamente, então esse mapa deve mostrar o lado dos parceiros (pet shops e laboratórios): catálogo, pedidos, campanhas e relatórios.

## Ligação com Analytics by Design
O épico **Motor inteligente** é o coração analítico do produto. O épico **Segurança e privacidade** é a governança que torna esses dados confiáveis e em conformidade com a LGPD, aplicando o princípio de *privacy by design*.
