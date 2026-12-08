---
dependencies:["US09 Motivo da recomendacao.teste.md", "US09 Motivo da recomendacao.grillme.md"]
---

# 🚀 [Compras] Saber por que um produto foi recomendado

**Eu, como** tutor (plano Grátis ou Plus),
**quero** saber por que um produto foi recomendado para o meu pet,
**para que** eu confie na sugestão e não receba nada fora de contexto.

> Origem: HU08 do [PRD v2](../08-aucuidado-prd-v2.md) · RF04, RF12, RF18 · RN07 e RN09 · CA11 e CA13 do PRD 06 · relato "cirurgia cardíaca fora de contexto"
> Relacionadas: [US01](US01%20Cadastrar%20o%20pet%20com%20o%20essencial.md) (perfil) · [US08](US08%20Comparar%20o%20preco%20por%20kg.md) (ofertas) · US20 (ave e peixe)
> Grill-me: [US09 Motivo da recomendacao.grillme.md](US09%20Motivo%20da%20recomendacao.grillme.md) · Testes: [US09 Motivo da recomendacao.teste.md](US09%20Motivo%20da%20recomendacao.teste.md)

---

### 1. 💼 Contexto de Negócio (O Porquê)

A dor central do produto é a recomendação genérica ou fora de contexto: 2 de 3 tutores nunca receberam sugestão adequada à fase de vida ou à saúde do pet, e um recebeu proposta de cirurgia cardíaca quando havia alternativas. Mostrar o motivo de cada recomendação ("Por que para o Thor") dá transparência, prova que o app conhece o pet e permite ao tutor descartar o que não serve.

### 🎨 Protótipo

Não há Figma. 🔗 [AuCuidado, Design de app mobile](https://claude.ai/artifact/RJKiLKW8tDW8hac6xFnNFU), bloco **"Recomendados para [nome]"** em Compras, "Orientações para [nome]" no Perfil e "Primeiros cuidados" no Perfil pronto.

---

### 2. 🖥️ Fluxo de Funcionamento (O Quê)

*   **Acesso**: Compras › "Recomendados para [nome]"; Perfil do pet › "Orientações para [nome]"; Início › "Dica para [nome]".
*   **Perfil**: tutor, Grátis ou Plus.
*   **Comportamento passo a passo**:
    *   *Passo 1*: Cada produto recomendado mostra nome, preço a partir de, e a linha **"Por que para [o/a] [nome]:"** com uma frase.
    *   *Passo 2*: Cada orientação mostra o texto, **"Por quê:"** com uma frase, e, quando houver, um botão de solução (ver produto, agendar, buscar profissional, editar remédio).
    *   *Passo 3*: No rodapé das orientações: *"Conteúdo ilustrativo. Converse com o veterinário [do/da] [nome]."*
    *   *Passo 4*: O tutor pode tocar em **"Não serve para [o/a] [nome]"** em um produto; ele some das recomendações daquele pet.
    *   *Passo 5*: Ao editar o perfil (peso, idade, condições), recomendações e orientações são recalculadas.

---

### 3. 📊 Campos e Dados Envolvidos (Os Dados)

*   **Dados do perfil usados**: espécie, raça, idade e fase de vida, peso e porte, castração, condições de saúde, alimentação, remédios, vacinas em dia.
*   **Produto**: espécies, portes, fases e condições a que atende.
*   **Motivo** (texto gerado): cita o dado do perfil que justificou a recomendação.
*   **Produtos dispensados** (por pet).

---

### 4. 🛑 Regras de Negócio e Restrições (Os Limites)

*   **RN01**: Só aparecem produtos compatíveis com a espécie, o porte e a fase de vida do pet.
*   **RN02**: Toda recomendação e toda orientação têm um motivo de uma frase que cita o dado do perfil usado (ex.: *"você marcou sobrepeso no perfil do Thor"*, *"a partir dos 7 anos…"*).
*   **RN03**: Com "Alergia alimentar", petiscos e alimentação natural ficam de fora, e só aparecem rações que tratam a condição. Ração light e hipoalergênica só aparecem para quem marcou a condição correspondente.
*   **RN04**: O app nunca recomenda procedimento médico nem afirma doença. Em sinais de risco, orienta procurar um veterinário.
*   **RN05**: Ordem das orientações: respostas do cadastro (vacinas, remédios, internação, castração), condições de saúde, fase de vida, raça, porte e espécie, cuidados gerais.
*   **RN06**: Todas as orientações têm o rodapé "Conteúdo ilustrativo. Converse com o veterinário [do/da] [nome]."
*   **RN07**: "Não serve para [o/a] [nome]" esconde o produto só daquele pet. O tutor pode rever em "Produtos dispensados" e trazer de volta.
*   **RN08**: Editar o perfil recalcula recomendações e orientações na hora.
*   **RN09**: Ave, peixe e outros não recebem produtos no protótipo; recebem a partir da US20 (ave e peixe).

---

### 5. 🚨 Cenários de Erro e Exceções

*   **Sem produtos**: *"Ainda não temos produtos para [o/a] [nome] nesta demo."* (no MVP: *"Ainda não temos produtos para [o/a] [nome]."*)
*   **Produto dispensado** (novo): *"Pronto, não vamos mais sugerir este produto para [o/a] [nome]."* com "Desfazer".
*   **Perfil incompleto** (novo): *"Complete o perfil [do/da] [nome] para receber recomendações mais certeiras."*

---

### 🧪 6. Critérios de Aceite (BDD - Gherkin)

#### Cenário 1: Motivo visível
*   **Dado** o Thor, cão idoso de porte grande.
*   **Quando** o tutor abre "Recomendados para Thor".
*   **Então** cada produto tem "Por que para o Thor:" com uma frase que cita idade, porte ou condição.

#### Cenário 2: Alergia alimentar
*   **Dado** a Mel com "Alergia alimentar" marcada.
*   **Então** não aparecem petiscos nem alimentação natural, e as rações exibidas tratam alergia.

#### Cenário 3: Dispensar produto
*   **Dado** um produto recomendado para o Thor.
*   **Quando** o tutor toca em "Não serve para o Thor".
*   **Então** o produto some das recomendações do Thor e continua aparecendo para a Mel, se for compatível.

#### Cenário 4: Nunca diagnosticar
*   **Dado** qualquer orientação ou recomendação.
*   **Então** o texto não afirma doença nem indica procedimento, e o rodapé de conteúdo ilustrativo aparece.

---

## 📎 Arquivos que acompanham a história
- [US09 Motivo da recomendacao.grillme.md](US09%20Motivo%20da%20recomendacao.grillme.md)
- [US09 Motivo da recomendacao.teste.md](US09%20Motivo%20da%20recomendacao.teste.md)
