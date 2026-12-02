# Aula 01 · Fullstack: o contrato entre a tela e a API (rascunho, 24/11/2026)

**Situação:** rascunho para o responsável. [A CONFIRMAR o nível]: o nível dele ainda não foi dito, então cada termo é explicado na primeira vez e há um glossário no fim. Se o nível for mais alto, a seção 1 encolhe.

**Leitura:** de 10 a 15 minutos. **Pré-requisito:** já ter visto uma tela chamar uma API.

**Ao fim da aula, você consegue:**
1. desenhar as 3 camadas de uma aplicação fullstack e dizer o que cada uma garante;
2. explicar por que a validação mora no servidor, mesmo quando a tela também valida;
3. separar "o código" de "o que está no ar" e de "a configuração de cada ambiente".

---

## 1. O conceito

### 1.1 As 3 camadas

Uma aplicação fullstack tem, no mínimo:

| Camada | Exemplo | Garante |
|---|---|---|
| **Cliente** (front-end) | uma tela em React ou Vue, servida pelo Vite | a experiência: mostrar, guiar e avisar cedo |
| **API** (back-end) | um serviço HTTP em Node | as regras: quem pode, o que é válido e o que é gravado |
| **Dados** | um banco ou um arquivo | a persistência: o que fica depois que todos desligam |

Entre o cliente e a API há um **contrato**: as rotas, os formatos de entrada e de saída, os códigos de erro e quem precisa estar autenticado. Ser fullstack é, sobretudo, **cuidar desse contrato dos 2 lados.**

### 1.2 O cliente não é confiável

Qualquer pessoa pode chamar a API sem a tela (com `curl`, por exemplo). Por isso:
- a validação **da tela** é para a experiência (avisar antes de enviar);
- a validação **da API** é para a regra (recusar o que é inválido).

Se só a tela valida, a regra não existe. Se só a API valida, a regra existe, mas a experiência é ruim.

### 1.3 Código, versão no ar e configuração

São 3 coisas diferentes, e boa parte dos erros fullstack nasce de confundi-las:
- **o código** é o que está no repositório;
- **a versão no ar** é o que foi publicado, que pode ser mais antiga que o código;
- **a configuração** é o que muda por ambiente: o endereço da API (`VITE_API_URL`), a porta (`PORT`), as origens aceitas (CORS) e o caminho base do site (`PUBLIC_URL`).

---

## 2. O nosso caso

Os casos abaixo estão no [`ia/aprendizados.md`](../ia/aprendizados.md), com o repositório e a data. Todos vêm do portfólio, revisado entre 03/11 e 24/11/2026.

### 2.1 O contrato do formato: "1500,50"

No my-money-app (09/11), a tela aceitava um valor no formato brasileiro, "1500,50", e a API recusava a vírgula. Os testes só usavam ponto, então tudo passava. A falha só apareceu ao percorrer a tela com valores reais.

**A lição de contrato:** o formato de um número é parte do contrato. Ou a tela converte antes de enviar, ou a API aceita os 2 formatos, mas **os 2 lados precisam concordar**, e o teste precisa usar o formato que o usuário digita.

### 2.2 O código não protege a API que está no ar

No controle-financas (16/11), as rotas sem autenticação foram removidas do código. A versão publicada, porém, ainda as tinha. Enquanto ninguém publica de novo, a correção não existe para quem usa.

**A lição:** um conserto de segurança só termina quando a versão no ar é conferida.

### 2.3 "HTTP 200" não prova nada sozinho

Em vários repositórios (huntweb-swapi, instagram-feed, niky e outros, de 03/11 a 06/11), o link do README respondia, mas o site era um build antigo, e em um caso era um site de outra pessoa. Dois links davam 404.

**A lição:** para saber o que está no ar, compare o HTML publicado com o repositório (o `title`, os caminhos e o autor), e não só o código de resposta.

### 2.4 A configuração de cada ambiente

- **No e2e** (aircnc, be-the-hero e dev-radar, 09/11): o Playwright sobe a tela e a API juntas. Ele só funcionou quando o `PORT`, o CORS e o `VITE_API_URL` foram passados pelo `env` do `webServer`. Sem isso, a tela chamava o endereço errado, e a API recusava a origem.
- **No caminho base** (movies, 09/11 e de novo em 24/11): no Git Bash do Windows, `PUBLIC_URL=/movies` virou `C:/Program Files/Git/movies`, e o build quebrou sem aviso. A correção é `MSYS_NO_PATHCONV=1`. A regra já estava escrita e voltou porque não foi lida antes. Por isso virou o item 25 do [checklist de autorrevisão](../processo/checklist-autorrevisao-scripts.md).

**A lição:** a configuração é parte da aplicação. Ela precisa estar escrita, testada no e2e e conferida em cada sistema operacional que roda o build.

---

## 3. Os erros comuns

### 3.1 Validar só na tela

**O erro:** a tela bloqueia o valor inválido, e a API grava o que chegar.

**Por que é perigoso:** a API é chamada sem a tela por scripts, por outra tela ou por quem quer abusar dela.

**O certo:** a API valida e responde com um erro claro (por exemplo, 400 com a mensagem do campo). A tela valida também, mas para avisar cedo.

### 3.2 Testar só o caminho feliz com dados de desenvolvedor

**O erro:** os testes usam "1500.50", um nome sem acento e uma pessoa sempre logada.

**O que acontece:** o caso 2.1. A tela e a API passam nos testes e falham com o primeiro usuário real.

**O certo:** o teste usa os dados como o usuário digita (vírgula, acento, campo vazio) e testa o que a API recusa, e não só o que ela aceita.

### 3.3 Dar a tarefa por pronta no merge

**O erro:** "o PR foi mesclado, então está resolvido".

**O que acontece:** o caso 2.2. O código mudou, e o que está no ar não.

**O certo:** a definição de pronto do projeto ([`processo/definicao-de-pronto.md`](../processo/definicao-de-pronto.md)) pede evidência. Para algo que está no ar, a evidência é conferir a versão publicada.

---

## 4. Três perguntas

1. A tela do my-money-app passa a converter "1500,50" em "1500.50" antes de enviar. A API ainda precisa validar o formato? Por quê?
2. Você corrigiu uma rota sem autenticação, e o PR foi mesclado. Que 2 coisas você confere antes de dizer que terminou?
3. O e2e passa na sua máquina e falha no CI com erro de CORS. Qual parte das 3 da seção 1.3 você investiga primeiro, e onde?

<details>
<summary>Respostas de referência</summary>

1. Sim. A API pode ser chamada sem a tela, e é ela que garante a regra. A conversão na tela melhora a experiência, mas não substitui a validação.
2. Primeiro, se a versão publicada foi atualizada: chamar a rota no ar sem autenticação e ver a recusa. Depois, se não sobrou outra rota ou outra versão no ar com o mesmo problema.
3. A configuração: as origens aceitas pela API e o endereço que a tela usa no CI (`VITE_API_URL`, `PORT` e CORS no `env` do `webServer`). O código é o mesmo nas 2 máquinas; o que muda é o ambiente.

</details>

---

## Glossário

| Termo | Quer dizer |
|---|---|
| **Front-end** | a parte que roda no navegador: a tela |
| **Back-end / API** | o serviço que recebe os pedidos da tela e aplica as regras |
| **Contrato** | o acordo entre a tela e a API: as rotas, os formatos, os erros e a autenticação |
| **CORS** | a regra do navegador que diz de quais origens (endereços) a API aceita pedidos |
| **Variável de ambiente** | um valor de configuração que muda por ambiente sem mudar o código |
| **Build** | o pacote gerado a partir do código e que é publicado |
| **e2e** | o teste de ponta a ponta: abre a tela de verdade e percorre o fluxo |
| **Caminho feliz** | o fluxo em que tudo dá certo. Os erros moram fora dele |

## Próxima aula (proposta)

A aula 02 pode tratar de **autenticação e sessão**: o token, onde guardá-lo e como a API confere quem está pedindo. [A CONFIRMAR] com o responsável, depois que ele disser o nível.
