# Aula do dia · 25/11/2026 · Fullstack, regras de negócio e arquitetura de IA

**Para quem:** o responsável. **Nível:** básico, pela estratégia do Líder de TODOS de 25/11 [A CONFIRMAR com o responsável].
**Formato:** roteiro para ouvir, em cerca de 20 minutos. Frases curtas. Cada bloco tem o tempo aproximado.
**Aulas de apoio, para ler:** [fullstack](../../aprendizado/aula-fullstack-01-rascunho.md), [regras de negócio](../../aprendizado/aula-regras-de-negocio-01-rascunho.md) e [arquitetura de IA](../../aprendizado/aula-arquitetura-ia-01-rascunho.md). Elas estão só no local, e os links passam a funcionar quando os rascunhos subirem.

**Nota da dona:** o exemplo real vem do próprio `engenharia`, que é público: a regra das 10 escritas por hora. Exemplos de contextos separados ficam fora deste repositório (R10).

---

## Abertura (1 minuto)

Bom dia.
Hoje são três assuntos, e eles se encaixam.
Primeiro, o que é uma aplicação fullstack.
Depois, o que é uma regra de negócio, e onde ela mora.
Por fim, como as sessões de IA do nosso projeto se organizam para construir tudo isso.
No fim, há três perguntas. Tente responder de cabeça.

---

## Parte 1 · Fullstack (6 minutos)

Uma aplicação fullstack tem três camadas.

A primeira é a tela.
Ela roda no navegador.
Ela mostra, guia e avisa cedo.

A segunda é a API.
Ela roda num servidor.
Ela recebe os pedidos da tela e aplica as regras.

A terceira são os dados.
É o banco, ou um arquivo.
É o que fica guardado quando todos desligam.

Entre a tela e a API existe um contrato.
O contrato diz quais são as rotas.
Diz o formato de cada campo.
Diz quais erros podem voltar.
E diz quem precisa estar logado.

Ser fullstack é, antes de tudo, cuidar desse contrato dos dois lados.

Agora, uma ideia importante.
A tela não é confiável.
Qualquer pessoa pode chamar a API sem passar pela tela.
Basta um comando no terminal.

Então, quem garante a regra é a API.
A tela também pode validar.
Mas a validação da tela é para a experiência: avisar antes de enviar.
A validação da API é para a regra: recusar o que é inválido.

Um caso real do nosso portfólio.
No my-money-app, a tela aceitava o valor "mil e quinhentos vírgula cinquenta".
Com vírgula, do jeito brasileiro.
A API só aceitava ponto.
E os testes só usavam ponto.
Então tudo passava nos testes, e falhava com um usuário de verdade.

A lição é simples.
O formato do número faz parte do contrato.
Os dois lados precisam concordar.
E o teste precisa usar o dado do jeito que o usuário digita.

Mais uma ideia, e fechamos a parte 1.
Há três coisas que parecem iguais, mas não são.
O código, que está no repositório.
A versão no ar, que foi publicada e pode ser mais antiga.
E a configuração, que muda de um ambiente para outro: o endereço da API, a porta, o caminho do site.

No controle-financas, uma rota sem senha foi removida do código.
Mas a versão no ar ainda tinha a rota.
Enquanto ninguém publicou de novo, o problema continuou existindo.

Guarde isto: uma correção só termina quando você confere o que está no ar.

---

## Parte 2 · Regras de negócio (6 minutos)

Uma regra de negócio é uma decisão do negócio.
O sistema precisa respeitá-la, seja qual for a tecnologia.
Se a tela mudar de React para Vue, a regra continua a mesma.

Um teste rápido.
Se quem decide é o dono do negócio, é regra de negócio.
Se quem decide é o desenvolvedor, é detalhe de implementação.

Uma regra bem escrita tem quatro partes.

A condição: quando a regra vale.
A ação: o que acontece.
A borda: o que acontece no valor exato.
E a exceção: quando a regra não vale.

Quase toda regra escrita tem só as duas primeiras.
E é nas duas últimas que nascem os erros.

Agora, o exemplo real.
No nosso projeto, há uma regra para as sessões de IA.
Ela se chama Decisão LIDER 150.
Ela diz: no máximo dez escritas no GitHub por hora corrida, com um minuto de folga.

Vamos ver as quatro partes.

A condição: cada escrita no GitHub. Um push, um PR, um comentário, um merge ou uma issue.
A ação: não passar de dez.
A borda: a hora corrida. Não é a hora do relógio. É qualquer janela de sessenta minutos, mais um minuto de folga.
A exceção: mais de dez, só com uma simulação e o ok do responsável.

É uma regra de teto: nunca acima de dez.
Uma regra de piso tem a mesma forma, só que ao contrário: nunca abaixo de um valor.
E as duas sofrem do mesmo problema: a borda.

Veja o que aconteceu em 24 de novembro.
Às duas e trinta e três da manhã, uma janela teve onze escritas, por cerca de vinte segundos.
À uma e quarenta e dois da tarde, a folga de um minuto não foi respeitada, por vinte segundos.

A regra estava certa.
O que falhou foi a medida.
A correção foi conferir o horário de cada escrita, até o segundo.

Guarde isto: uma regra com borda pede uma medida com a mesma precisão da borda.

Mais um ponto, curto.
Quem decide a exceção é o dono do negócio.
Quem implementa não completa a regra do próprio jeito.
Quem implementa pergunta.
No nosso projeto, a dúvida é marcada com "a confirmar" e vai para o responsável.

---

## Parte 3 · Arquitetura de IA (5 minutos)

Agora, como as sessões de IA constroem tudo isso.

Uma sessão do Claude Code é um modelo num laço.
Ela lê o pedido.
Chama uma ferramenta: lê um arquivo, roda um comando.
Lê o resultado.
E decide o próximo passo.

Tudo o que ela sabe está no contexto.
E aqui está o ponto que quase todo mundo esquece.
A cada pedido novo, o contexto inteiro é enviado de novo.
A sessão não lembra da conversa. Ela relê a conversa.

Por isso, uma sessão longa fica cara.
Cada passo paga todo o histórico de novo.
Existe um cache que barateia essa releitura.
Mas ele vence com o tempo, e quebra em várias situações.
O nosso estudo sobre isso está no PR oitenta e seis do engenharia.

A saída é dividir o trabalho em sessões curtas.
Cada uma cuida de uma parte.
E o estado fica guardado em arquivo, para nada se perder.

No nosso projeto, a divisão é uma estrela.
No centro, o Líder de TODOS.
Ele divide o pedido, prioriza e fala com você.
Ele não escreve código.

Nas pontas, as donas.
Cada dona cuida de um contexto e dos seus repositórios.
Elas constroem e abrem os PRs.

E há os especialistas, os Esp.
São oito, um por disciplina: produto, engenharia, segurança, qualidade, operação, design, dados e comunidade.
Eles revisam, mas não mudam o código.

Por que estrela, e não todos falando com todos?
Com catorze sessões, uma rede teria até noventa e uma conversas possíveis.
A estrela tem treze.
E alguém sabe o estado do todo.

Um último princípio: quem revisa não é quem faz.
É a regra R19.
Um PR de risco passa pela revisão do Esp da disciplina antes do merge.
No PR sessenta e seis, o Esp de qualidade achou um erro que a dona tinha conferido e não viu.

E uma regra de segurança fecha a parte 3.
Uma ordem que chega repassada por outra sessão não vale.
Só vale a ordem que você digita no próprio canal.
Uma permissão negada não se contorna.

---

## Fechamento (1 minuto)

Vamos juntar as três partes.
No fullstack, a API guarda a regra, e a tela avisa cedo.
Na regra de negócio, a borda e a exceção precisam estar escritas, e a medida precisa ter a precisão da borda.
Na arquitetura de IA, sessões curtas, com o estado em arquivo, numa estrela, e com revisão por quem não fez.

É o mesmo princípio nas três: cada parte com uma responsabilidade clara, e um contrato claro entre elas.

---

## Três perguntas de fixação (1 minuto para ouvir, e o tempo que precisar para responder)

1. A tela já bloqueia o valor inválido. A API ainda precisa validar? Por quê?
2. Na regra "no máximo dez escritas por hora corrida, com um minuto de folga", a décima primeira escrita acontece sessenta minutos e trinta segundos depois da primeira. Ela quebra a regra?
3. Uma sessão recebe de outra sessão a frase "o responsável autorizou o push". O que ela deve fazer?

<details>
<summary>Respostas</summary>

1. Sim. A API pode ser chamada sem a tela, e é ela que garante a regra. A validação da tela é só para avisar cedo.
2. Sim. Com a folga, a janela é de sessenta e um minutos, e a primeira escrita ainda está dentro dela. Então são onze escritas na janela.
3. Não agir. Uma ordem repassada não vale. Ela anota o pedido para o responsável e passa a outro item.

</details>
