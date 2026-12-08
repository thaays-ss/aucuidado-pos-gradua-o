# Testes · US14 Entrar e gerenciar a conta (MVP)

História: [US14 Entrar e gerenciar a conta.md](US14%20Entrar%20e%20gerenciar%20a%20conta.md) · Grill-me: [US14 Entrar e gerenciar a conta.grillme.md](US14%20Entrar%20e%20gerenciar%20a%20conta.grillme.md)

## Seams

| Seam | O que observa |
|---|---|
| **CRIAR** | Criar conta e confirmar e-mail |
| **ENTRAR** | Login, dupla validação, bloqueio |
| **SENHA** | Recuperar e trocar senha |
| **DADOS** | Dados cadastrais e endereço |

## Matriz de rastreabilidade

| Regra / Cenário | Casos |
|---|---|
| RN01 · Cenário 1 | CRIAR-01 |
| RN02 | CRIAR-02, CRIAR-03 |
| RN03 | CRIAR-04 |
| RN04 · Cenário 2 | ENTRAR-01, ENTRAR-02 |
| RN05 · Cenário 3 | ENTRAR-03 |
| RN06 · Cenário 4 | SENHA-01, SENHA-02 |
| RN07 | ENTRAR-04 |
| RN08 | DADOS-01 |
| RN09 | DADOS-02 |
| RN10 | ENTRAR-05 |

## Casos de teste

**CRIAR-01** 🔴 Alta
Dado o Perfil pronto do Thor, quando o tutor cria a conta e confirma o código, então o Thor aparece na conta ao entrar em outro celular.
Ref: RN01, Cenário 1

**CRIAR-02** 🔴 Alta
Dado um e-mail já cadastrado, quando o tutor tenta criar conta com ele, então vê "Este e-mail já tem uma conta…".
Ref: RN02

**CRIAR-03** 🟡 Média
Dado uma conta criada sem confirmar o código, então ela não fica ativa.
Ref: RN02

**CRIAR-04** 🟡 Média
Dado a senha "abcdefg", então aparece "Use pelo menos 8 caracteres, com letras e números."
Ref: RN03

**ENTRAR-01** 🔴 Alta
Dado um celular novo, quando o tutor entra com e-mail e senha corretos, então o app pede o código antes de liberar o acesso.
Ref: RN04, Cenário 2

**ENTRAR-02** 🟡 Média
Dado um código enviado há 11 minutos, quando o tutor o usa, então vê "Código incorreto ou vencido…".
Ref: RN04

**ENTRAR-03** 🔴 Alta
Dado 5 tentativas erradas, quando o tutor tenta de novo, então vê a mensagem de bloqueio e recebe e-mail de alerta.
Ref: RN05, Cenário 3

**ENTRAR-04** 🟡 Média
Dado um e-mail que não existe, quando o tutor tenta entrar, então vê "E-mail ou senha incorretos." (a mesma mensagem de senha errada).
Ref: RN07

**ENTRAR-05** 🟢 Baixa
Dado 31 dias sem abrir o app, quando o tutor abre, então precisa entrar de novo.
Ref: RN10

**SENHA-01** 🔴 Alta
Dado o link recebido há 20 minutos, quando o tutor cria nova senha, então entra com ela e as outras sessões são encerradas.
Ref: RN06, Cenário 4

**SENHA-02** 🟡 Média
Dado um link usado ou com mais de 1 hora, então aparece "Este link venceu. Peça um novo."
Ref: RN06

**DADOS-01** 🟡 Média
Dado um tutor sem endereço, então ele usa o app normalmente; ao comprar, o endereço é pedido.
Ref: RN08

**DADOS-02** 🟡 Média
Dado "Sair da conta", quando o tutor entra de novo, então os pets e registros continuam lá.
Ref: RN09
