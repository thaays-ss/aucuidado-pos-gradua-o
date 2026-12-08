---
dependencies:["US12 Achar atendimento publico.teste.md", "US12 Achar atendimento publico.grillme.md"]
---

# 🚀 [Comunidade] Achar atendimento público

**Eu, como** Seu Valdi, tutor que quer gastar pouco (plano Grátis ou Plus),
**quero** achar castração, vacina e consulta gratuitas ou de baixo custo perto de mim,
**para que** eu cuide do Thor sem gastar muito.

> Origem: HU11 do [PRD v2](../08-aucuidado-prd-v2.md) · RF20 · RM14 · CA17 · único item da Comunidade no MVP
> Relacionadas: [US06](US06%20Agendar%20a%20vacina%20pelo%20lembrete.md) (link no agendamento) · US15 (consentimento de localização)
> Grill-me: [US12 Achar atendimento publico.grillme.md](US12%20Achar%20atendimento%20publico.grillme.md) · Testes: [US12 Achar atendimento publico.teste.md](US12%20Achar%20atendimento%20publico.teste.md)

---

### 1. 💼 Contexto de Negócio (O Porquê)

Para o Seu Valdi, vacina é coisa de campanha e veterinário é só na emergência, por causa do custo. Serviços públicos e de baixo custo (castração gratuita, vacinação antirrábica, hospitais veterinários públicos, SinPatinhas) existem, mas a informação é espalhada. Reunir esses serviços por região, com destaque para o que o pet precisa, aproxima o app do tutor que mais sofre com preço, sem depender de moderação, como o fórum.

### 🎨 Protótipo

Não há Figma. 🔗 [AuCuidado, Design de app mobile](https://claude.ai/artifact/RJKiLKW8tDW8hac6xFnNFU), aba **Comunidade › Atendimento público** (5 serviços, com sugestão personalizada) e link "Ver atendimento público" no agendamento.

---

### 2. 🖥️ Fluxo de Funcionamento (O Quê)

*   **Acesso**: Comunidade › "Atendimento público"; link no agendamento (US06).
*   **Perfil**: tutor, Grátis ou Plus.
*   **Comportamento passo a passo**:
    *   *Passo 1*: A tela mostra, no topo, o **destaque para [o/a] [nome]** (ex.: castração, se o pet não é castrado).
    *   *Passo 2*: Abaixo, a lista de serviços, com filtros por tipo: Castração, Vacinação, Consulta, Microchip e registro.
    *   *Passo 3*: Cada card mostra tipo, nome, preço ("Gratuito" ou valor), endereço, distância, horário, como acessar (ex.: agendamento por site ou telefone), fonte e data de atualização.
    *   *Passo 4*: Ao tocar, abre o detalhe com "Como chegar" (abre o mapa do celular) e "Ligar" ou "Abrir site".
    *   *Passo 5*: No MVP, a lista é da região do tutor: pelo CEP do endereço ou pela localização, se ele permitir.

---

### 3. 📊 Campos e Dados Envolvidos (Os Dados)

*   **Serviço**: tipo, nome, órgão ou entidade, preço, endereço, região atendida, horário, como acessar, requisitos (ex.: comprovante de residência), fonte (link) e data de atualização.
*   **Região do tutor** (MVP): CEP do endereço ou localização (com consentimento, US15).
*   **Destaque**: calculado a partir do perfil do pet.

---

### 4. 🛑 Regras de Negócio e Restrições (Os Limites)

*   **RN01**: O destaque segue o perfil: pet não castrado e não filhote → castração; vacinas "Não sei", "Não" ou atrasadas → vacinação; sem microchip → microchip e registro (SinPatinhas). Sem nenhum desses, não há destaque.
*   **RN02**: Todo serviço mostra fonte e data de atualização. Serviços sem atualização há mais de 6 meses não aparecem (MVP).
*   **RN03**: Preço é "Gratuito" ou o valor em R$; nunca "a partir de" sem valor.
*   **RN04** *(MVP)*: A lista é filtrada pela região: localização, se permitida; senão, CEP do endereço; sem nenhum dos dois, o app pede o CEP.
*   **RN05** *(MVP)*: Curadoria manual no início (RM14). O tutor pode tocar em "Informar problema" se a informação estiver errada.
*   **RN06**: O app não agenda serviço público; leva ao canal oficial (site, telefone, endereço).
*   **RN07**: No protótipo, os 5 serviços são fictícios ou de exemplo e rotulados como tal.

---

### 5. 🚨 Cenários de Erro e Exceções

*   **Sem região (MVP)** (novo): *"Informe seu CEP para ver os serviços perto de você."*
*   **Nada na região (MVP)** (novo): *"Ainda não temos serviços públicos cadastrados na sua região. Estamos ampliando a lista."*
*   **Informar problema (MVP)** (novo): *"Obrigado. Vamos conferir esta informação."*

---

### 🧪 6. Critérios de Aceite (BDD - Gherkin)

#### Cenário 1: Destaque de castração
*   **Dado** o Thor, adulto e não castrado.
*   **Quando** o tutor abre "Atendimento público".
*   **Então** vê no topo o destaque de castração gratuita para o Thor.

#### Cenário 2: Dados do serviço
*   **Dado** a lista de serviços.
*   **Então** cada card mostra tipo, preço ("Gratuito" ou valor), endereço, horário, fonte e data de atualização.

#### Cenário 3: Sem CEP (MVP)
*   **Dado** um tutor sem endereço e sem permissão de localização.
*   **Quando** abre "Atendimento público".
*   **Então** vê *"Informe seu CEP para ver os serviços perto de você."*

---

## 📎 Arquivos que acompanham a história
- [US12 Achar atendimento publico.grillme.md](US12%20Achar%20atendimento%20publico.grillme.md)
- [US12 Achar atendimento publico.teste.md](US12%20Achar%20atendimento%20publico.teste.md)
