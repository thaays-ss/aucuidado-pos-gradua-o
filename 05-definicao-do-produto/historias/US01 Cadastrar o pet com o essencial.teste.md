# Testes · US01 Cadastrar o pet com o essencial

História: [US01 Cadastrar o pet com o essencial.md](US01%20Cadastrar%20o%20pet%20com%20o%20essencial.md) · Grill-me: [US01 Cadastrar o pet com o essencial.grillme.md](US01%20Cadastrar%20o%20pet%20com%20o%20essencial.grillme.md)

Abordagem TDD: os testes verificam comportamento visível ao tutor nos *seams* abaixo, sem testar detalhes internos.

## Seams

| Seam | O que observa |
|---|---|
| **ENTRADA** | Boas-vindas e consentimento |
| **VALID** | Validação dos campos do cadastro |
| **NAV** | Avançar, voltar, pular e completar depois |
| **RASC** | Rascunho salvo e recuperado |
| **PRONTO** | Perfil pronto: cálculos e 3 primeiros cuidados |
| **AVISO** | Aviso "Complete o perfil" na aba Pet |

## Matriz de rastreabilidade

| Regra / Cenário | Casos |
|---|---|
| RN01 · Cenário 6 | ENTRADA-01, ENTRADA-02 |
| RN02 | VALID-01, VALID-02, VALID-03 |
| RN03 · Cenário 1 | NAV-01, NAV-02, NAV-03 |
| RN04 · Cenário 5 | VALID-04, VALID-05 |
| RN05 · Cenário 2 | VALID-06, VALID-07, VALID-08, VALID-09 |
| RN06 · Cenário 3 | RASC-01, RASC-02 |
| RN07 | PRONTO-01, PRONTO-02 |
| RN08 · Cenário 1 | PRONTO-03, PRONTO-04 |
| RN09 · Cenário 4 | AVISO-01, AVISO-02, AVISO-03, AVISO-04 |
| RN10 | VALID-10 |
| RN11 | RASC-03 |
| RN12 | NAV-04, NAV-05 |
| RN13 | PRONTO-05 |

## Casos de teste

### ENTRADA

**ENTRADA-01** 🔴 Alta
Dado o primeiro acesso, quando o tutor toca em "Cadastrar meu pet" e depois em "Concordo e continuar", então vê o passo 1 ("Passo 1 de 8") e a data do consentimento é registrada.
Ref: RN01, Cenário 6

**ENTRADA-02** 🔴 Alta
Dado a tela de consentimento, quando o tutor toca em "Agora não", então vê a explicação, volta às Boas-vindas e nenhum dado é salvo.
Ref: RN01, Cenário 6

### VALID

**VALID-01** 🔴 Alta
Dado o passo 1 sem espécie escolhida, quando toca em "Continuar", então vê "Escolha o tipo de pet para continuar." e não avança.
Ref: RN02

**VALID-02** 🔴 Alta
Dado o passo 2 com nome vazio, quando toca em "Continuar", então vê "Falta o nome do pet."; com 31 caracteres, vê "O nome precisa ter até 30 caracteres."
Ref: RN02, RN05

**VALID-03** 🟡 Média
Dado o passo 2 sem sexo, quando toca em "Continuar", então vê "Falta escolher macho ou fêmea."
Ref: RN02

**VALID-04** 🔴 Alta
Dado um cão no passo 3 sem raça, quando toca em "Continuar", então vê "Falta escolher a raça." e não avança.
Ref: RN04

**VALID-05** 🟡 Média
Dado um peixe no passo 3 sem raça, quando toca em "Continuar", então avança para o passo 4.
Ref: RN04, Cenário 5

**VALID-06** 🔴 Alta
Dado um cão no passo 4, quando digita peso 250, então vê "Confira o peso: 250 kg está acima do esperado para um cão. Use vírgula para decimais, ex.: 12,5." e não avança.
Ref: RN05, Cenário 2

**VALID-07** 🟡 Média
Dado um gato no passo 4, quando digita peso 0,2, então vê a mensagem de peso abaixo do esperado para um gato.
Ref: RN05

**VALID-08** 🟡 Média
Dado o passo 4, quando informa 0 anos e 0 meses, então vê "Informe pelo menos 1 mês de idade."
Ref: RN05

**VALID-09** 🟢 Baixa
Dado o passo 5, quando digita um microchip com 12 números, então vê "Confira o microchip: ele tem 15 números e você digitou 12."
Ref: RN05

**VALID-10** 🟡 Média
Dado um tutor com um pet chamado Thor, quando cadastra outro pet chamado Thor, então vê "Você já tem um pet chamado Thor. Quer continuar mesmo assim?" e pode continuar.
Ref: RN10

### NAV

**NAV-01** 🔴 Alta
Dado o passo 5, quando toca em "Pular", então vai para o passo 6 sem erro.
Ref: RN03

**NAV-02** 🔴 Alta
Dado o passo 5, quando toca em "Completar depois", então vai direto ao Perfil pronto.
Ref: RN03, Cenário 1

**NAV-03** 🟡 Média
Dado que o tutor preencheu metade do passo 6, quando toca em "Pular", então o que preencheu fica salvo e aparece ao voltar ao passo 6.
Ref: RN03

**NAV-04** 🟡 Média
Dado o passo 4 preenchido, quando toca em "Voltar" até o passo 2 e avança de novo, então os dados dos passos 2 a 4 continuam preenchidos.
Ref: RN12

**NAV-05** 🟡 Média
Dado um cão com raça e peso preenchidos, quando volta ao passo 1 e escolhe "Gato", então vê o aviso de troca de espécie e, ao confirmar, raça, peso e vacinas ficam vazios.
Ref: RN12

### RASC

**RASC-01** 🔴 Alta
Dado que o tutor parou no passo 3 e recarregou o app, quando abre as Boas-vindas, então vê "Continuar o cadastro do [nome]" e volta ao passo 3 com os dados.
Ref: RN06, Cenário 3

**RASC-02** 🟢 Baixa
Dado um rascunho com mais de 30 dias, quando o tutor abre o app, então o rascunho continua disponível.
Ref: RN06

**RASC-03** 🟡 Média
Dado um rascunho, quando o tutor toca em "Começar de novo", então vê "Apagar o cadastro do [nome] e começar de novo?" e, ao confirmar, o cadastro recomeça no passo 1 vazio.
Ref: RN11

### PRONTO

**PRONTO-01** 🔴 Alta
Dado um cão de 8 anos e 30 kg, quando conclui o cadastro, então vê "Idoso" e "Grande".
Ref: RN07

**PRONTO-02** 🟡 Média
Dado um golden retriever de 15 meses, quando conclui o cadastro, então vê "Filhote".
Ref: RN07

**PRONTO-03** 🔴 Alta
Dado qualquer cadastro concluído, então o Perfil pronto mostra exatamente 3 cuidados, cada um com "Por quê:" e o nome do pet.
Ref: RN08, Cenário 1

**PRONTO-04** 🔴 Alta
Dado que o tutor pulou o passo 5, quando vê o Perfil pronto, então um dos 3 cuidados é o convite para registrar as vacinas e, ao tocar, abre o passo 5.
Ref: RN08

**PRONTO-05** 🟢 Baixa
Dado o Perfil pronto da Mel (fêmea), então os textos usam "a Mel", têm no máximo um "!" e os números estão no padrão brasileiro.
Ref: RN13

### AVISO

**AVISO-01** 🔴 Alta
Dado que o tutor pulou os passos 5 a 8, quando abre a aba Pet, então vê "Complete o perfil do [nome] para receber orientações melhores" e, ao tocar, abre o passo 5.
Ref: RN09, Cenário 4

**AVISO-02** 🟡 Média
Dado o aviso visível, quando o tutor toca em "Agora não", então o aviso some e volta depois de 7 dias.
Ref: RN09

**AVISO-03** 🟡 Média
Dado que o tutor completou os passos 5 a 8, quando abre a aba Pet, então o aviso não aparece.
Ref: RN09

**AVISO-04** 🟡 Média
Dado que o tutor respondeu os passos 5, 6 e 8 e escolheu "Informar depois" no passo 7, quando abre a aba Pet, então o aviso continua aparecendo e, ao tocar, abre o passo 7.
Ref: RN09
