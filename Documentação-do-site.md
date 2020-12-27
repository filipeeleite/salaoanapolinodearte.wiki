##  1. Informações funcionais

Bem vindo ao GitHub do Projeto/site Salão Anapolino de Arte!

Aqui é abordado sobre a organização do site, como tudo está sendo projetado e construído.

Sua concepção iniciou-se em outubro de 2020.

Este site foi estruturado para ter a menor quantidade de páginas possíveis, justamente para se ter um menu limpo, com o mínimo de opções, e que suas páginas sejam organizadas por função.

O site tem seu conteúdo dividido em dois contextos:
- Edição atual
- Edições anteriores

> Este segundo contexto, foi moldado dentro de uma única página. (Edições anteriores) 

O primeiro, foi subdividido para o quê o visitante possa se interessar atualmente:
- Conhecer
- Se informar mais e,
- Se inscrever e se informar sobre esta etapa

A partir daí temos 4 divisões principais.

## 2. Divisões principais do site

Bom, daqui se tem estas divisões:
> Edição atual:
- **Conhecer** - ``index.html``
- **Se informar mais** - ``mais-informacoes.html``
- **Se inscrever** - ``ìnscricao.html`` e,
> Edições anteriores:
- **Edições anteriores** - ``edicoes-anteriores.html``

## 3. Subdivisões
Em cada página, cada bloco que agrupa suas informações específicas, é uma ``<div>``  que está sendo identificada com classe, como por exemplo ``.main-ed-anteriores``.

![](https://github.com/filipeeleite/salaoanapolinodearte/blob/main/demo/exemplo_de_bloco.png)

O layout, onde cada bloco se posiciona e ocupa, no projeto está sendo declarado por meio de ``grid-areas``, alterando no ``.css``específico de cada página para se trocar a posição de algum bloco.

## 4. Espaços disponíveis para as páginas
Tem-se em consideração que as páginas reajam entre estas medidas:
- De 320 pixels a 640 pixels ---> ambiente "mobile"
- De 640 pixels para mais ---> ambiente "desktop"
