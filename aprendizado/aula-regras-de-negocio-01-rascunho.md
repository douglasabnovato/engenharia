# Aula 01 · Regras de negócio: escrever a regra para que ela possa ser testada (rascunho, 24/11/2026)

**Situação:** rascunho para o responsável. [A CONFIRMAR o nível]: o nível dele ainda não foi dito, então cada termo é explicado na primeira vez e há um glossário no fim. Se o nível for mais alto, a seção 1 encolhe.

**Leitura:** de 10 a 15 minutos. **Pré-requisito:** nenhum.

**Ao fim da aula, você consegue:**
1. separar uma regra de negócio de um detalhe de tela ou de tecnologia;
2. escrever uma regra com a condição, a ação, a **borda** e a **exceção**;
3. achar numa regra as 4 perguntas que mais geram retrabalho.

---

## 1. O conceito

### 1.1 O que é uma regra de negócio

Uma **regra de negócio** é uma decisão do negócio que o sistema precisa respeitar, qualquer que seja a tela ou a linguagem. Por exemplo: "um pedido acima de R$ 500 precisa de aprovação". Se amanhã a tela mudar de React para Vue, a regra continua a mesma.

Um jeito simples de reconhecer: se quem decide é o dono do negócio, é regra de negócio. Se quem decide é o desenvolvedor, é detalhe de implementação.

### 1.2 As 4 partes de uma regra bem escrita

| Parte | Pergunta | Exemplo |
|---|---|---|
| **Condição** | quando a regra vale? | um pedido acima de R$ 500 |
| **Ação** | o que acontece? | o pedido vai para aprovação |
| **Borda** | e no valor exato? | R$ 500,00 precisa ou não? "acima" quer dizer `>` ou `>=`? |
| **Exceção** | quando a regra não vale? | o cliente com contrato anual |

A maioria das regras escritas tem só as 2 primeiras partes. **As outras 2 são onde nascem os erros**, porque cada desenvolvedor as completa do seu jeito.

### 1.3 Uma regra é uma frase testável

Se a regra está bem escrita, dá para tirar dela os testes sem perguntar nada a ninguém:
- um caso que **deve** disparar a regra;
- um caso que **não deve**;
- um caso **na borda**;
- um caso **na exceção**.

Se para escrever um desses testes você precisa perguntar a alguém, a regra está incompleta.

---

## 2. O nosso caso

### 2.1 Uma regra de processo com borda: a Decisão LIDER 150

O nosso projeto tem regras de negócio do próprio processo. Uma delas é a Decisão LIDER 150: **no máximo 10 escritas no GitHub por hora corrida, com 1 minuto de folga.**

Ela nasceu de um desvio: no ciclo 15 da noite de 23/11, a sessão "arquitetura de IA" fez 13 escritas num ciclo. Repare como a regra já veio com as 4 partes:
- **condição:** uma escrita no GitHub (push, PR, comentário, merge ou issue);
- **ação:** não passar de 10;
- **borda:** a "hora corrida", que é qualquer janela de 60 minutos e não a hora do relógio, mais 1 minuto de folga;
- **exceção:** mais de 10 só com uma simulação e o ok do responsável (a regra R18).

Mesmo assim, a borda pegou 2 vezes no dia 24/11:
- às 02h33, a janela teve 11 escritas por cerca de 20 segundos;
- às 13h42, a folga de 1 minuto não foi respeitada por 20 segundos.

A correção não mudou a regra: mudou **a medida**. Desde então, a sessão confere o horário de cada escrita no GitHub, até o segundo. **Uma regra com borda exige uma medida com a mesma precisão da borda.**

### 2.2 As 4 perguntas que mais geram retrabalho

O script de triagem da formacao-dev passou por 5 PRs com revisão R19, e os mesmos achados se repetiram. Eles viraram os 4 primeiros itens do [checklist de autorrevisão](../processo/checklist-autorrevisao-scripts.md) (a origem está no [comentário do formacao-dev#360](https://github.com/learnTECH-community/formacao-dev/pull/360#issuecomment-7136550228)):

1. **A borda:** toda borda usa o mesmo operador em todo lugar (`>=` num lugar e `>` em outro é um erro), e há teste no valor exato e num abaixo?
2. **A janela de tempo:** a janela é um timestamp completo com fuso, testada com `-03:00` e com `Z`? "Hoje" em São Paulo não é "hoje" em UTC depois das 21h.
3. **O limite calado:** quando a leitura tem um `--limit`, o relatório avisa se bateu nele? Senão, "não achei" pode querer dizer "não li tudo".
4. **A lista vazia:** se a lista de referência vier vazia, o script avisa e para? Senão, "nenhum problema" pode querer dizer "não havia nada para comparar".

Repare que nenhuma das 4 é sobre a linguagem. São todas sobre **a borda e a exceção** da regra.

### 2.3 O denominador também é regra: a % do MVP

A proposta da regra 154, que ainda não entrou no repositório e espera a ORDEM 154 (está na branch `feature/2026-11-24-regra-mvp-issues`), diz que a % do painel é **os critérios atendidos ÷ os critérios que se aplicam.** O "que se aplicam" é a exceção da regra, e muda o resultado:
- No `engenharia`, o [`docs/MVP.md`](../docs/MVP.md) tem 12 critérios: 4 atendem, 5 são parciais e 3 não se aplicam (não há tela nem site).
- Com o denominador certo, são 4 ÷ 9, ou 44%. Se alguém dividisse pelos 12, daria 33%, e o repositório pareceria pior do que é.
- Ainda há exceções abertas, como o C2 "no ar" num repositório só de documentação. Elas estão marcadas como pergunta ao responsável, e não decididas por quem calcula.

**A lição:** quem decide a exceção é o dono do negócio. Quem implementa pergunta, não completa.

### 2.4 O formato também é regra

No my-money-app (09/11, no [`ia/aprendizados.md`](../ia/aprendizados.md)), a tela aceitava "1500,50" e a API recusava a vírgula. "O valor usa o formato brasileiro" é uma regra de negócio que ninguém escreveu, e cada lado completou de um jeito.

---

## 3. Os erros comuns

### 3.1 A regra sem borda

**O erro:** "o pedido acima de R$ 500 precisa de aprovação", sem dizer o que acontece em R$ 500,00.

**O que acontece:** a tela usa `>=`, a API usa `>`, e o pedido de exatamente R$ 500,00 se comporta de um jeito em cada lugar.

**O certo:** escrever a borda na regra e ter um teste com o valor exato.

### 3.2 A regra escondida no código

**O erro:** a regra só existe num `if` dentro da tela.

**O que acontece:** ninguém sabe que ela existe até mudar a tela, e a API, chamada direto, não a respeita.

**O certo:** a regra fica escrita num lugar só (um documento ou uma decisão) e é aplicada no servidor. A tela pode repeti-la para avisar cedo.

### 3.3 O desenvolvedor decide a exceção

**O erro:** quem implementa completa a regra do jeito que acha melhor, sem perguntar.

**O que acontece:** a regra "funciona", mas não é a do negócio, e o erro só aparece quando um usuário cai na exceção.

**O certo:** marcar a dúvida (no nosso projeto, com [A CONFIRMAR]) e perguntar a quem decide, como no denominador da seção 2.3.

---

## 4. Três perguntas

1. A regra diz "no máximo 10 escritas por hora". Escreva os 4 casos de teste da seção 1.3 para ela: um que dispara, um que não dispara, um na borda e um na exceção.
2. Um relatório diz "0 issues sem critério do MVP", mas a leitura usou `--limit 30` e o repositório tem 45 issues. O que a regra 3 da seção 2.2 pede que o relatório diga?
3. Um repositório tem 12 critérios: 6 atendem e 4 não se aplicam. Qual é a %? Quem decide se um critério "não se aplica"?

<details>
<summary>Respostas de referência</summary>

1. Dispara: a 11ª escrita, 30 minutos depois da 1ª. Não dispara: a 10ª escrita na mesma janela. Borda: a 11ª escrita 60 minutos e 30 segundos depois da 1ª, que cai dentro da folga de 1 minuto e por isso ainda dispara; com 61 minutos e 1 segundo, a 1ª escrita já saiu da janela, e não dispara. Exceção: a 11ª escrita com a simulação e o ok do responsável.
2. Que a leitura bateu no limite e que o resultado vale só para as 30 primeiras issues. Ou, melhor, ler todas antes de concluir.
3. 6 ÷ 8, ou 75%. Quem decide é o dono do negócio (no nosso caso, o responsável). Quem calcula marca a dúvida e pergunta.

</details>

---

## Glossário

| Termo | Quer dizer |
|---|---|
| **Regra de negócio** | uma decisão do negócio que o sistema precisa respeitar, qualquer que seja a tecnologia |
| **Borda** | o valor exato em que a regra muda de comportamento |
| **Exceção** | o caso em que a regra não vale |
| **Janela de tempo** | o intervalo usado pela regra. Na "hora corrida", são os últimos 60 minutos a partir de agora |
| **Fuso** | o deslocamento da hora em relação ao UTC. `-03:00` é o horário de Brasília, e `Z` é o UTC |
| **Denominador** | o número de baixo de uma divisão. Na % do MVP, são os critérios que se aplicam |
| **Retrabalho** | uma rodada a mais de revisão por um problema que podia ter sido evitado antes |

## Próxima aula (proposta)

A aula 02 pode tratar de **onde mora a regra**: o domínio separado da tela e do banco, e como testar a regra sem subir a aplicação. [A CONFIRMAR] com o responsável, depois que ele disser o nível.
