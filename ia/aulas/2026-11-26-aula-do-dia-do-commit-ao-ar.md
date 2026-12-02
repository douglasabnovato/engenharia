# Aula do dia · 26/11/2026 · Do commit ao ar: o fluxo Git, o CI e a revisão

**Para quem:** o responsável. **Nível:** básico, como na aula de 25/11 [A CONFIRMAR o nível].
**Formato:** um roteiro para ouvir, em cerca de 10 a 13 minutos, com frases curtas. Cada bloco traz o tempo aproximado.
**Por que hoje:** é quinta-feira, o dia do merge da sprint na `main`.
**Liga com:** a [aula de 25/11](2026-11-25-aula-do-dia-fullstack-regras-ia.md), que dizia que "uma correção só termina quando você confere o que está no ar". Hoje a aula mostra o caminho até lá.

---

## Abertura (1 minuto)

Bom dia.
Ontem a aula foi sobre o que construir: a tela, a API e a regra.
Hoje é sobre o caminho que o código faz até chegar ao ar.
São três partes.
O fluxo Git, que diz por onde o código passa.
O CI, que confere o código no caminho.
E a revisão, que é o olhar de outra pessoa, ou de outra sessão.
No fim, há três perguntas.

---

## Parte 1 · O fluxo Git (5 minutos)

Uma branch é uma linha de trabalho separada.
Você muda o código nela sem mexer no que já está pronto.

No nosso projeto, o código passa por três branches, sempre na mesma ordem.

A primeira é a feature.
Ela tem a data do dia no nome.
É o trabalho de um dia, ou de um ciclo de uma sessão.

A segunda é a sprint.
O nome dela tem a data da próxima quinta-feira.
Hoje, por exemplo, é a "developer barra sprint 2026-11-26".
Ela junta o trabalho da semana.

A terceira é a principal, a main.
É o que vale. É o que vai para o ar.

O caminho é sempre este: da feature para a sprint, e da sprint para a main.
Nunca da feature direto para a main.

Por que três degraus, e não um só?
Porque cada degrau é uma chance de achar um erro antes que ele chegue ao ar.
A feature pode quebrar à vontade.
A sprint precisa estar inteira.
E a main precisa estar sempre boa.

E quem pode passar de um degrau para o outro?
Da feature para a sprint, a sessão dona mescla, com o CI verde e com a revisão.
Da sprint para a main, quem mescla é você, toda quinta.

Há regras que nunca mudam.
Nada de force push, que reescreve o histórico.
Nada de pular as verificações.
E todo commit feito com IA leva uma linha dizendo isso.

Agora, um ponto importante, e um caso real.
A main deveria ser protegida.
Protegida quer dizer: o GitHub recusa um push direto, e exige o PR e o CI verde.
Isso se configura com um ruleset.
No engenharia, hoje cedo, a resposta do GitHub para as regras da main foi uma lista vazia.
Ou seja: a main ainda não tem proteção.
Hoje, quem segura a main é a disciplina das sessões, e não o GitHub.
Criar o ruleset é seu, porque é configuração de conta.
Está na sua lista como prioridade zero.

Guarde isto: uma regra que só depende de disciplina vale até o primeiro descuido. A proteção da main transforma a regra em trava.

---

## Parte 2 · O CI (5 minutos)

CI quer dizer integração contínua.
É um robô que roda a cada mudança.
Ele baixa o código, roda os testes e diz: verde ou vermelho.

No engenharia, o CI se chama "verificar".
Ele confere os links de todos os documentos e roda os testes dos scripts.

Ele foi melhorado nesta semana, em três passos. Cada passo virou um PR.

O primeiro passo, no PR setenta e um.
O CI passou a rodar também quando o código chega à main.
Antes, ele só rodava nos PRs.
Sem isso, ninguém sabia se a main, depois do merge, continuava verde.

O segundo passo, no PR setenta e cinco.
O CI deixou de rodar duas vezes o mesmo commit.
Antes, ele rodava no push da feature e de novo no PR.
O dobro de tempo, para a mesma resposta.
E, desde o PR setenta e um, há uma trava extra: se chega um commit novo na mesma branch, o CI cancela a rodada antiga.
Mas, na main, nada é cancelado, porque cada commit da main precisa da sua prova.

O terceiro passo, no PR setenta e seis.
As peças que o CI usa foram fixadas pela impressão digital, o SHA.
Uma peça do CI é como uma biblioteca de outra pessoa.
Se você aponta só para a versão, alguém pode trocar o conteúdo por trás do mesmo nome.
Com o SHA, se o conteúdo muda, a impressão digital não bate, e nada roda.
É uma proteção contra um ataque à cadeia de fornecimento.

Guarde isto: o CI verde só prova o que ele testa. Se ele não roda na main, ele não prova nada sobre a main.

---

## Parte 3 · A revisão (4 minutos)

O CI confere o que dá para automatizar.
A revisão confere o resto: a ideia, a borda, o caso esquecido.

No nosso projeto, a regra é a R19.
Um PR de risco, como um script ou um workflow, é revisado pelo especialista da disciplina.
A revisão termina num veredito: aprovado, aprovado com ressalvas ou pedir mudanças.
O merge na sprint só acontece com o CI verde e com um veredito de aprovado, com ou sem ressalvas.

E um PR só de documentação?
Esse tem a autorrevisão da dona, com o que ela conferiu escrito no PR.
A não ser quando o Líder pede a R19, como nas aulas desta semana.

Duas lições reais, tiradas do nosso arquivo de aprendizados.

A primeira lição.
Um PR foi mesclado antes da segunda passada da revisão.
E precisou de correção depois.
Desde então, o merge espera todas as passadas.

A segunda lição.
Algumas issues foram fechadas quando o trabalho chegou à sprint.
Mas a sprint ainda não é o ar.
Seis issues tiveram de ser reabertas.
Desde então, a issue só fecha depois do merge na main. Antes disso, a sessão comenta a evidência.

As duas lições dizem a mesma coisa.
Pronto é pronto no fim do caminho, e não no meio.

---

## Fechamento (1 minuto)

Vamos juntar as três partes.
O fluxo Git dá os degraus: feature, sprint e main.
O CI confere cada degrau, inclusive o último.
A revisão traz o olhar de quem não escreveu.
E a proteção da main transforma tudo isso de combinado em trava.

Hoje é quinta.
Primeiro, a cadeia de três PRs entra na sprint.
Depois, a sprint entra na main.
E, se o ruleset sair hoje, a main passa a se proteger sozinha.

---

## Três perguntas de fixação

1. Por que o código não vai da feature direto para a main?
2. O CI ficou verde em todos os PRs da semana. Isso garante que a main está verde depois do merge? O que o PR setenta e um mudou?
3. O trabalho de uma issue foi mesclado na sprint. A sessão pode fechar a issue?

<details>
<summary>Respostas</summary>

1. Cada degrau é uma chance de achar o erro antes do ar. A feature pode quebrar, a sprint junta e confere a semana, e a main fica sempre boa. O merge na main é seu, uma vez por semana.
2. Não. O merge pode juntar mudanças que, sozinhas, passavam. O #71 fez o CI rodar também no push da `main`, então cada commit da `main` tem a sua prova.
3. Não. A issue só fecha depois do merge na principal. Antes disso, a sessão comenta a evidência. Fechar na sprint obrigou a reabrir 6 issues.

</details>

---

**As fontes desta aula:**
- [`processo/fluxo-git.md`](../../processo/fluxo-git.md)
- [`.github/workflows/verificar.yml`](../../.github/workflows/verificar.yml)
- [`ia/aprendizados.md`](../aprendizados.md), seção "Permissões do agente" e "Issues e Projects"
- [#71](https://github.com/douglasabnovato/engenharia/pull/71), [#75](https://github.com/douglasabnovato/engenharia/pull/75) e [#76](https://github.com/douglasabnovato/engenharia/pull/76)
- `gh api repos/douglasabnovato/engenharia/rules/branches/main`, que deu `[]` em 26/11/2026, às 08h19
