---
dependencies:["US08 Comparar o preco por kg.teste.md", "US08 Comparar o preco por kg.grillme.md"]
---

# 🚀 [Compras] Comparar o preço por kg entre lojas

**Eu, como** Seu Valdi, tutor que compra pelo preço (plano Grátis ou Plus),
**quero** comparar o preço por kg da ração em lojas diferentes,
**para que** eu gaste menos sem trocar de ração toda hora.

> Origem: HU05 do [PRD v2](../08-aucuidado-prd-v2.md) · RF13 · RN07 (ofertas) · RM09 · CA08 do PRD 06
> Relacionadas: [US07](US07%20Aviso%20antes%20da%20racao%20acabar.md) (gatilho "Ver ofertas") · US09 (motivo da recomendação) · US10 (recompra) · US18 (checkout)
> Grill-me: [US08 Comparar o preco por kg.grillme.md](US08%20Comparar%20o%20preco%20por%20kg.grillme.md) · Testes: [US08 Comparar o preco por kg.teste.md](US08%20Comparar%20o%20preco%20por%20kg.teste.md)

---

### 1. 💼 Contexto de Negócio (O Porquê)

Para o Seu Valdi, o medo é gastar demais. Pacotes de tamanhos diferentes escondem o preço real, e frete e prazo mudam a conta. Mostrar lado a lado o preço do pacote, o **preço por kg**, o frete, o prazo e a avaliação, e quanto ele economiza por mês, transforma a preferência de compra (Economia, Equilíbrio, Qualidade) em uma decisão rápida. Para a Juliana, o mesmo comparador ordena por avaliação.

### 🎨 Protótipo

Não há Figma. 🔗 [AuCuidado, Design de app mobile](https://claude.ai/artifact/RJKiLKW8tDW8hac6xFnNFU), tela **Ofertas** (Compras › "Ver ofertas").

---

### 2. 🖥️ Fluxo de Funcionamento (O Quê)

*   **Acesso**: Compras › "Ver ofertas" na ração ou em um produto recomendado; lembrete de ração › "Ver ofertas".
*   **Perfil**: tutor, Grátis ou Plus.
*   **Comportamento passo a passo**:
    *   *Passo 1*: A tela mostra o produto (nome, tamanho do pacote) e as ofertas das 3 lojas.
    *   *Passo 2*: Cada oferta mostra loja, **preço do pacote**, **preço por kg** (R$ 0,00/kg), **frete**, **prazo de entrega**, **avaliação** e, quando houver, os selos "Mais bem avaliada", "Economiza R$ X por mês" e "Sem estoque agora".
    *   *Passo 3*: A ordem inicial segue a preferência de compra do tutor. O seletor de ordenação permite trocar: "Menor preço por kg", "Entrega mais rápida", "Mais bem avaliadas".
    *   *Passo 4*: Ao tocar em "Escolher", o tutor segue para comprar só desta vez ou configurar a recompra (US10).

```mermaid
flowchart TD
  A[Ver ofertas] --> B[3 lojas na ordem da preferência]
  B -->|Trocar ordenação| B
  B -->|Escolher| C{Como comprar?}
  C -->|Só desta vez| D[US18 checkout]
  C -->|Recompra| E[US10 configurar]
```

---

### 3. 📊 Campos e Dados Envolvidos (Os Dados)

*   **Preço do pacote** (R$), **preço por kg** (preço ÷ peso do pacote, R$ 0,00/kg), **frete** (R$ ou "Grátis"), **prazo** (dias), **avaliação** (0 a 5, uma casa decimal), **estoque** (sim ou não).
*   **Economia mensal** (calculada, selo): (preço por kg mais caro − preço por kg da oferta) × consumo × 30 ÷ 1000.
*   **Ordenação** (escolha única): padrão pela preferência de compra.

---

### 4. 🛑 Regras de Negócio e Restrições (Os Limites)

*   **RN01**: Sempre mostrar o preço por kg, no formato R$ 0,00/kg, ao lado do preço do pacote.
*   **RN02**: Ordem inicial pela preferência: **Economia** = menor preço por kg; **Qualidade** = maior avaliação; **Equilíbrio** (ou sem preferência) = 0,5 × preço normalizado invertido + 0,5 × avaliação normalizada.
*   **RN03**: Ofertas sem estoque vão para o fim, com "Sem estoque agora", e não podem ser escolhidas.
*   **RN04**: O selo "Economiza R$ X por mês" só aparece quando a economia for de pelo menos R$ 1,00, calculada com o consumo do pet (US07). Sem consumo conhecido, o selo não aparece.
*   **RN05**: O selo "Mais bem avaliada" vai para a oferta de maior avaliação.
*   **RN06**: O frete considera regras da loja (ex.: grátis acima de R$ 130); o valor exibido no card é o do pacote, e o total aparece na configuração (US10) ou no checkout (US18).
*   **RN07**: No protótipo, as lojas são fictícias: Lojinha do Bairro (× 1,07, 1 dia, 4,8, frete grátis), PetMais Online (× 0,93, 3 dias, 4,4, R$ 9,90), Agropecuária Boa Vista (× 1,00, 2 dias, 4,6, R$ 12,90, grátis acima de R$ 130).
*   **RN08** *(MVP)*: Preço, estoque, frete e prazo vêm da API das lojas parceiras (RM09) e são reconfirmados no checkout (US18). Se uma loja não responder, a oferta não aparece.

---

### 5. 🚨 Cenários de Erro e Exceções

*   **Todas sem estoque** (novo): *"Nenhuma loja tem esta ração agora. Veja rações parecidas para [o/a] [nome]."* com "Ver parecidas".
*   **Loja fora do ar (MVP)** (novo): a oferta some e aparece *"Algumas lojas não responderam. Mostrando as ofertas disponíveis."*
*   **Nenhuma oferta (MVP)** (novo): *"Não conseguimos carregar as ofertas agora. Tente de novo em instantes."*

---

### 🧪 6. Critérios de Aceite (BDD - Gherkin)

#### Cenário 1: Ordem por economia
*   **Dado** o Seu Valdi com preferência "Economia".
*   **Quando** abre "Ver ofertas" da ração do Thor.
*   **Então** vê as 3 lojas com preço, preço por kg, frete, prazo e avaliação, e a primeira é a de menor preço por kg (PetMais Online).

#### Cenário 2: Selo de economia
*   **Dado** um consumo de 300 g/dia e diferença de R$ 2,00/kg entre a oferta mais cara e a mais barata.
*   **Então** a mais barata mostra "Economiza R$ 18,00 por mês".

#### Cenário 3: Sem estoque
*   **Dado** uma loja sem estoque.
*   **Então** ela aparece no fim com "Sem estoque agora" e o botão "Escolher" fica indisponível.

#### Cenário 4: Trocar ordenação
*   **Dado** a ordem por economia.
*   **Quando** o tutor escolhe "Mais bem avaliadas".
*   **Então** a Lojinha do Bairro (4,8) passa a ser a primeira.

---

## 📎 Arquivos que acompanham a história
- [US08 Comparar o preco por kg.grillme.md](US08%20Comparar%20o%20preco%20por%20kg.grillme.md)
- [US08 Comparar o preco por kg.teste.md](US08%20Comparar%20o%20preco%20por%20kg.teste.md)
