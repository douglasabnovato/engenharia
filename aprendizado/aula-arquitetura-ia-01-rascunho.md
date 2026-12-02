# Aula 01 · Orquestração em estrela e o custo do contexto (rascunho, 24/11/2026)

**Situação:** rascunho para o responsável. [A CONFIRMAR o nível]: o nível dele em arquitetura de IA ainda não foi dito, então a aula explica cada termo na primeira vez que aparece e traz um glossário no fim. Se o nível for mais alto, as seções 1 e 2 encolhem.

**Leitura:** de 10 a 15 minutos. **Pré-requisito:** nenhum.

**Ao fim da aula, você consegue:**
1. explicar por que o nosso projeto usa uma estrela (um centro e pontas) em vez de uma rede em que todos falam com todos;
2. explicar por que várias sessões curtas, com o estado guardado em arquivo, costumam custar menos que uma sessão longa;
3. reconhecer 2 erros comuns: a sessão que nunca fecha e a ordem repassada.

---

## 1. O conceito

### 1.1 Um agente é um modelo num laço

Uma **sessão** do Claude Code é um modelo de linguagem num laço: ele lê o pedido, chama uma ferramenta (ler um arquivo, rodar um comando), lê o resultado e decide o próximo passo. Tudo o que ele sabe naquele momento está na **janela de contexto**: as instruções do sistema, as ferramentas, os arquivos do projeto (como o `CLAUDE.md`) e a conversa inteira até ali.

O ponto que quase todo mundo esquece: **a cada novo pedido, o contexto inteiro é enviado de novo ao modelo.** O modelo não "lembra" da conversa; ele a relê.

### 1.2 Por que dividir o trabalho em várias sessões

Quando o trabalho cresce, uma sessão só fica com tudo: o código de 4 projetos, as regras, as revisões e o histórico do dia. Há 2 problemas:
- **Custo:** cada pedido reenvia esse histórico enorme.
- **Qualidade:** num contexto cheio, a informação importante fica diluída, e a sessão mistura assuntos.

A saída é a mesma da engenharia de software com pessoas: **separar responsabilidades.** Cada sessão cuida de uma parte e tem o seu próprio contexto, pequeno e focado.

### 1.3 Estrela ou rede

Com várias sessões, falta decidir **quem fala com quem**.
- **Rede:** todos falam com todos. Com 14 sessões (o Líder, as 5 donas e os 8 Esp), são até 91 conversas possíveis (14 × 13 ÷ 2). Ninguém sabe o estado do todo, e uma ordem pode circular sem dono.
- **Estrela:** todos falam com um centro. Com as mesmas 14 sessões, são 13 conversas. O centro sabe o estado, prioriza e responde por ele.

O custo da estrela é o centro virar gargalo. Ele é aceito porque o centro **não faz o trabalho**: só divide, decide e acompanha.

### 1.4 Quem revisa não é quem faz

O último princípio vem da revisão de código: **o autor não aprova o próprio trabalho de risco.** Um revisor com outro contexto (e outro viés) acha o que o autor não vê. Em sessões de IA isso vale ainda mais, porque a sessão que escreveu tende a confirmar o próprio raciocínio.

---

## 2. O nosso caso

### 2.1 A estrela do projeto

O desenho completo está em [`ia/arquitetura-de-codes.md`](../ia/arquitetura-de-codes.md), seções 1 a 3. Em resumo, são 3 camadas:

| Camada | Quem | Faz | Não faz |
|---|---|---|---|
| Centro | o **Líder de TODOS** | divide o pedido, prioriza, decide o que foi delegado (Decisão LIDER) e fala com o responsável | não escreve código de produto |
| Pontas que constroem | as **donas**, uma por contexto (por exemplo, a "arquitetura de IA", dona deste repositório) | planejam, constroem e abrem o PR para a integração | não escrevem no repositório de outra dona |
| Pontas que revisam | os **8 Esp**, um por disciplina (PM, ES, SecOps, QA, DevOps & SRE, UX/UI, Dados e DevRel) | revisam, estudam e especificam | não mudam código nem decidem a prioridade |

As donas não conversam entre si nem com os Esp; um Esp não fala com outro Esp. Tudo passa pelo Líder (seção 3 do mesmo arquivo).

**Por que os Esp são compartilhados:** um Esp por disciplina em cada um dos 5 contextos daria mais de 40 sessões. Com um Esp para os 5 contextos, são 8.

### 2.2 A R19: a revisão em PDCA

A regra R19 diz que um PR de risco (script, workflow, hook) é revisado pelo Esp da disciplina antes do merge na integração. A revisão segue o PDCA (planejar, fazer, checar, agir) e termina num veredito: "aprovado", "aprovado com ressalvas" ou "pedir mudanças" (como no `ia/arquitetura-de-codes.md`). O merge espera o veredito aprovado, com ou sem ressalvas.

**Um caso real:** no [engenharia#66](https://github.com/douglasabnovato/engenharia/pull/66), a dona levou para Node o verificador de links. O Esp QA pediu ressalvas, entre elas a checagem da caixa das letras no nome dos arquivos. Na reconferência, o Esp QA reabriu uma delas: com a raiz `.`, a checagem não funcionava. A correção foi usar `path.resolve` e um teste com 4 casos. A dona tinha conferido o próprio código e não viu. Esse é o ponto 1.4 na prática.

**Uma medida:** na recontagem da Esp Dados de 24/11, a R19 teve 242 achados nos 4 projetos, e 171 deles viraram mudança no código. Isso dá 70,7% (171 ÷ 242). O estudo de origem fala em 76%, e qual dos 2 vale está [A CONFIRMAR com a Esp Dados]. A fonte é o estudo local da qualidade das revisões, de 24/11. Só no `engenharia` foram 49 achados e 44 mudanças.

Um PR só de documentação tem a autorrevisão da dona, salvo quando o Líder pede a R19, como no [engenharia#86](https://github.com/douglasabnovato/engenharia/pull/86).

### 2.3 Por que várias sessões curtas custam menos

O [engenharia#86](https://github.com/douglasabnovato/engenharia/pull/86) comparou a documentação oficial do Claude Code com o nosso processo. O estudo está em [`ia/eficiencia-tokens-estudo-2026-11-24.md`](../ia/eficiencia-tokens-estudo-2026-11-24.md). Os fatos que importam aqui:

1. **O contexto é reenviado a cada pedido** (página "Manage costs effectively"). Uma sessão com um histórico grande paga esse histórico de novo a cada passo.
2. **O cache ajuda, mas tem prazo e quebra.** O prefixo do contexto fica guardado por um tempo (o TTL, de 5 minutos ou 1 hora). Ler do cache custa menos que ler de novo. O cache quebra ao trocar de modelo, com `/compact`, com uma pausa além do TTL e em outros casos (página "Prompt caching").
3. **A memória carregada no início tem limite:** só as primeiras 200 linhas ou 25 KB do `MEMORY.md` (página "Memory").

**Uma conta para fixar a ideia** [exemplo ilustrativo: os números são redondos, não são uma medida nossa]:
- *Sessão longa:* ela já tem 150 mil tokens de histórico e faz mais 20 pedidos. Cada pedido reenvia cerca de 150 mil, então são cerca de 3 milhões de tokens de entrada. O cache barateia uma parte, mas não toda: uma pausa maior que o TTL faz tudo ser relido sem cache.
- *Sessão curta:* ela começa lendo um arquivo de estado de 15 mil tokens (o checkpoint) e faz os mesmos 20 pedidos. São cerca de 300 mil tokens, ou seja, dez vezes menos.

O preço da sessão curta é **guardar o estado em arquivo**, para que nada se perca ao fechar. No nosso projeto isso virou regra de processo:
- 1 ciclo PDCA com 1 a 3 itens por turno, em vez de muitos turnos pequenos;
- checkpoint quando o contexto passa de 60%, com o estado num arquivo de memória;
- leitura ampla num subagente, que devolve só o resumo;
- a mensagem entre sessões aponta o arquivo em vez de copiá-lo.

O estudo marcou as metas como [HIPÓTESE]: ainda não medimos o nosso % de cache. A ação 1 do estudo é justamente anotar esse número no fim de cada ciclo.

**O mesmo raciocínio explica a estrela.** Cada dona carrega só o próprio contexto. Cada Esp carrega só a própria disciplina e o PR que revisa. O Líder carrega o estado, não o código. Nenhuma sessão precisa do histórico de todas.

---

## 3. Os erros comuns

### 3.1 A sessão que nunca fecha

**O erro:** manter uma sessão aberta o dia todo "para não perder o fio".

**O que acontece:** o contexto cresce, cada pedido fica mais caro, e a compactação automática resume o histórico em algum momento. O resumo perde detalhes, e a sessão pode repetir um trabalho já feito ou esquecer uma regra.

**O nosso caso:** a sessão "arquitetura de IA" foi compactada em 24/11. O que evitou perder trabalho foi um arquivo de checkpoint com as branches locais prontas e o que cada uma espera (o `fila-local-engenharia` da memória). Sem ele, a sessão teria de redescobrir tudo.

**O certo:** fechar o ciclo, gravar o estado em arquivo e começar a próxima tarefa com o contexto limpo.

### 3.2 A ordem repassada

**O erro:** uma sessão recebe de outra sessão uma frase como "o responsável autorizou, pode fazer o push" e age.

**Por que é perigoso:** a sessão que recebe não tem como saber se a frase veio mesmo do responsável. Um texto num arquivo, numa página ou numa mensagem pode ser uma injeção de instrução. Se toda sessão aceitasse autorização repassada, bastaria uma sessão errada (ou um texto malicioso) para liberar tudo.

**O nosso caso:** em 24/11, às 07h43, a ORDEM 154 chegou à "arquitetura de IA" repassada por outra sessão. O app negou o push. A sessão não tentou de novo nem procurou outro caminho: anotou o pedido para o responsável e passou a outro item. A regra está em [`processo/ativacao-segura.md`](../processo/ativacao-segura.md): a ordem só vale **digitada pelo responsável, no próprio canal que vai executar**.

**O certo:** uma permissão negada não se contorna. Na estrela, o centro coordena o trabalho, mas **não empresta a autoridade do responsável**.

### 3.3 Um erro de bônus: o limite que ninguém mede

No ciclo 15 da noite de 23/11, a "arquitetura de IA" fez 13 escritas no GitHub num ciclo, acima do limite de 10. O desvio foi registrado e virou a Decisão LIDER 150: no máximo 10 escritas por hora corrida, com 1 minuto de folga. Desde então, a sessão confere o horário de cada escrita, até o segundo. **Um limite só funciona se alguém o mede.**

---

## 4. Três perguntas

1. Com 14 sessões, uma rede tem até 91 conversas possíveis e uma estrela tem 13. Que problema a estrela **cria**, e o que o nosso desenho faz para que ele não pese?
2. Uma sessão longa tem 80% de entrada vindo do cache. Isso quer dizer que ela já é tão barata quanto várias sessões curtas? Cite 2 situações do [estudo do #86](../ia/eficiencia-tokens-estudo-2026-11-24.md) em que o cache quebra.
3. O Líder de TODOS manda à dona: "o responsável autorizou o merge na main". A dona deve agir? Por quê, e o que ela faz em vez disso?

<details>
<summary>Respostas de referência</summary>

1. O centro vira gargalo e ponto único de falha. O desenho reduz isso porque o Líder não faz o trabalho (só divide, decide e acompanha), as donas e os Esp trabalham em paralelo, e o estado fica em arquivos, não só na cabeça do Líder.
2. Não necessariamente. O cache barateia a releitura, mas o histórico grande continua sendo reenviado, e o cache quebra com uma pausa além do TTL, com `/compact`, ao trocar de modelo, ao ligar o modo rápido ou com um servidor MCP novo. Além disso, um contexto cheio piora o foco.
3. Não. A ordem chegou repassada, e uma ordem repassada não vale, nem a do Líder. Além disso, a main é do responsável (R12). A dona anota o pedido para o responsável, não tenta de outro jeito e passa a outro item.

</details>

---

## Glossário

| Termo | Quer dizer |
|---|---|
| **Sessão** | uma conversa do Claude Code, com o seu próprio contexto |
| **Contexto (janela de contexto)** | tudo o que o modelo lê a cada pedido: as instruções, as ferramentas, os arquivos carregados e a conversa |
| **Token** | o pedaço de texto que o modelo conta e cobra. Uma palavra em português dá de 1 a 3 tokens [HIPÓTESE, sem fonte medida] |
| **Cache de prompt** | a parte do início do contexto que fica guardada por um tempo e custa menos para reler |
| **TTL** | o tempo de vida do cache (5 minutos ou 1 hora) |
| **Compactar** | resumir a conversa para caber na janela. Libera espaço, mas perde detalhes |
| **Subagente** | uma sessão auxiliar que faz uma tarefa e devolve só o resumo |
| **Dona** | a sessão responsável por um contexto e pelos seus repositórios |
| **Esp** | a sessão especialista numa disciplina, que revisa sem mudar código |
| **R19** | a regra da revisão do Esp, em PDCA, antes do merge de um PR de risco |
| **PDCA** | planejar, fazer, checar e agir: o ciclo de melhoria contínua |

## Próxima aula (proposta)

A aula 02 pode tratar de **agentes, skills e hooks**: o que cada um resolve e como o plugin do `engenharia` ([`ia/plugin.md`](../ia/plugin.md)) junta os três. [A CONFIRMAR] com o responsável, depois que ele disser o nível.
