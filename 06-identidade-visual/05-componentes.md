> Projeto G2 · Personalização do relacionamento entre pet shops e tutores · Produto: **AuCuidado**


# Componentes

Componentes iniciais do app. Para usar em HTML: carregue [tokens/tokens.css](tokens/tokens.css) e depois [tokens/componentes.css](tokens/componentes.css). Todas as classes começam com `ac-`.

## Button

Dispara uma ação. O rótulo é sempre um verbo que diz o que acontece ("Salvar perfil", "Ativar recompra"), nunca "OK" ou "Clique aqui".

**O que você fornece:** o rótulo, a variante e o handler. Use `<button>`; para navegação, `<a class="ac-btn …">`.

| Variante | Classe | Quando usar |
| --- | --- | --- |
| Primário | `ac-btn--primary` | A ação principal da tela. Uma por tela. |
| Secundário | `ac-btn--secondary` | Ações de apoio ao lado do primário. |
| Acento | `ac-btn--accent` | Só para compra e recompra. O pink sinaliza que há dinheiro envolvido. |
| Fantasma | `ac-btn--ghost` | Recusar, pular, cancelar. |

Tamanhos: o padrão tem 48px de altura (alvo de toque confortável no celular); `ac-btn--sm` tem 36px, para ações dentro de cards. `ac-btn--block` ocupa a largura toda, comum no rodapé das telas do app.

**Estados:** hover clareia levemente; o foco do teclado mostra o anel `focus` de 2px; desabilitado usa `surface-200` com texto `ink-muted`. Prefira explicar por que algo está indisponível em vez de só desabilitar.

**Não faça:** dois botões primários lado a lado; botão de acento para ações que não envolvem compra; rótulo em caixa alta.

**Exemplo:**

```html
<div class="ac-stage">
  <button class="ac-btn ac-btn--primary" type="button">Salvar perfil</button>
  <button class="ac-btn ac-btn--secondary" type="button">Adicionar vacina</button>
  <button class="ac-btn ac-btn--accent" type="button">Ativar recompra</button>
  <button class="ac-btn ac-btn--ghost" type="button">Agora não</button>
  <button class="ac-btn ac-btn--primary" type="button" disabled>Salvar perfil</button>
  <button class="ac-btn ac-btn--primary ac-btn--sm" type="button">Ver prontuário</button>
</div>
```

## Input

Campo de texto com rótulo visível acima, usado no cadastro do perfil do pet e no prontuário.

**O que você fornece:** um `label` ligado ao `input` por `for`/`id`, o valor e, quando houver, um texto de ajuda. Em caso de erro: adicione `ac-field--error` no container, `aria-invalid="true"` no campo e aponte `aria-describedby` para a mensagem.

- O rótulo fica sempre visível. Placeholder não substitui rótulo.
- O texto de ajuda diz o formato esperado (data DD/MM/AAAA, peso em kg com vírgula).
- A mensagem de erro diz o que aconteceu e como corrigir, sem culpar o tutor: "Confira a data: a vacina não pode ter sido aplicada no futuro."
- Peça só o necessário para recomendar bem. Cada campo a mais no perfil precisa justificar o que melhora para o pet.

**Exemplo:**

```html
<div class="ac-stage ac-stage--col">
  <div class="ac-field">
    <label class="ac-label" for="nome-pet">Nome do pet</label>
    <input class="ac-input" id="nome-pet" value="Luna">
    <span class="ac-help">Como você chama o pet no dia a dia.</span>
  </div>
  <div class="ac-field ac-field--error">
    <label class="ac-label" for="peso-pet">Peso (kg)</label>
    <input class="ac-input" id="peso-pet" value="250" aria-invalid="true" aria-describedby="peso-erro">
    <span class="ac-help" id="peso-erro">Confira o peso: 250 kg está acima do esperado para um cão. Use vírgula para decimais, ex.: 12,5.</span>
  </div>
</div>
```

## Tag

De uma a três palavras que descrevem o pet ou um estado: espécie, raça, fase de vida, "Vacinas em dia", "Recompra ativa".

**O que você fornece:** o texto e, para estados, um ícone de 14px antes dele.

| Classe | Quando usar |
| --- | --- |
| `ac-tag` | Atributos do pet (espécie, raça, idade). Sem significado de estado. |
| `ac-tag--primary` | Estado positivo ou concluído. Sempre com ícone de check. |
| `ac-tag--accent` | Algo ligado a compra ou novidade. |

Tags não são clicáveis. Para filtros, use um chip feito com `<button>` e `aria-pressed`.

**Exemplo:**

```html
<div class="ac-stage">
  <span class="ac-tag">Cão</span>
  <span class="ac-tag">Golden retriever</span>
  <span class="ac-tag ac-tag--primary"><svg viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M3 8.5l3 3 7-7"/></svg>Vacinas em dia</span>
  <span class="ac-tag ac-tag--accent">Recompra ativa</span>
</div>
```

## PetCard

Resumo do perfil de um pet: foto ou inicial, nome, raça, idade, peso e até duas tags de estado. É a peça central do app, porque tudo no AuCuidado parte do perfil do pet.

**O que você fornece:** nome, espécie ou raça, idade, peso, a foto (sem foto, a inicial do nome em `brand-tinta` sobre `brand-lilas`) e as tags.

- Idade em linguagem de tutor: "7 meses", "3 anos", nunca a data de nascimento.
- Peso com uma casa decimal e vírgula: "18,4 kg".
- No máximo duas tags. A primeira descreve a fase de vida; a segunda, o estado de saúde.
- O card inteiro leva ao perfil completo. Um único destino por card.

**Exemplo:**

```html
<div class="ac-stage">
  <article class="ac-petcard" aria-label="Perfil da Luna">
    <div class="ac-petcard__avatar" aria-hidden="true">L</div>
    <div class="ac-petcard__body">
      <h3 class="ac-petcard__name">Luna</h3>
      <p class="ac-petcard__meta">Golden retriever · 7 meses · 18,4 kg</p>
      <div class="ac-petcard__tags">
        <span class="ac-tag">Filhote</span>
        <span class="ac-tag ac-tag--primary"><svg viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M3 8.5l3 3 7-7"/></svg>Vacinas em dia</span>
      </div>
    </div>
  </article>
</div>
```

## Reminder

Linha de lembrete de cuidado: vacina, remédio, consulta ou ração acabando. Diz o que é, quando, e oferece uma ação.

**O que você fornece:** o ícone, o título (nome da vacina, remédio ou produto), o prazo em linguagem natural e, se houver, uma ação.

| Estado | Classe | Prazo escrito como |
| --- | --- | --- |
| Em dia | `ac-reminder--ok` | "Em dia · próxima em 03/2027" |
| Vencendo | `ac-reminder--warning` | "Vence em 12 dias", "Acaba em cerca de 5 dias" |
| Atrasado | `ac-reminder--late` | "Atrasada há 4 dias" |

- O estado sempre aparece em palavra e ícone, nunca só na cor.
- Ração e produtos usam o botão de acento ("Recomprar"); saúde usa o secundário ("Agendar", "Registrar").
- Atraso não é bronca. Nada de "Você esqueceu!". Diga o fato e o próximo passo.

**Exemplo:**

```html
<div class="ac-stage ac-stage--col">
  <div class="ac-reminder ac-reminder--ok">
    <div class="ac-reminder__icon"><svg viewBox="0 0 20 20" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M4 10.5l4 4 8-9"/></svg></div>
    <div class="ac-reminder__text"><p class="ac-reminder__title">Antirrábica</p><p class="ac-reminder__when">Em dia · próxima em 03/2027</p></div>
    <span></span>
  </div>
  <div class="ac-reminder ac-reminder--warning">
    <div class="ac-reminder__icon"><svg viewBox="0 0 20 20" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M5 7h10l-1 10H6L5 7z"/><path d="M7.5 7V5.5a2.5 2.5 0 0 1 5 0V7"/></svg></div>
    <div class="ac-reminder__text"><p class="ac-reminder__title">Ração Premium Filhote</p><p class="ac-reminder__when">Acaba em cerca de 5 dias</p></div>
    <button class="ac-btn ac-btn--accent ac-btn--sm" type="button">Recomprar</button>
  </div>
  <div class="ac-reminder ac-reminder--late">
    <div class="ac-reminder__icon"><svg viewBox="0 0 20 20" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M10 6v5"/><path d="M10 14.5v.01"/><circle cx="10" cy="10" r="7.5"/></svg></div>
    <div class="ac-reminder__text"><p class="ac-reminder__title">V10 (reforço)</p><p class="ac-reminder__when">Atrasada há 4 dias</p></div>
    <button class="ac-btn ac-btn--secondary ac-btn--sm" type="button">Agendar</button>
  </div>
</div>
```
