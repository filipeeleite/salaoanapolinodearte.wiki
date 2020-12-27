## Informações funcionais do site

Bem vindo ao GitHub do Site Salão Anapolino de Arte!

Aqui abordo sobre a organização do site, como tudo foi distribuído.

Este site foi estruturado para ter a menor quantidade de páginas possíveis, justamente para se ter um menu limpo, com o mínimo de opções, e que suas páginas sejam organizadas por função.

O site tem seu conteúdo dividido em dois contextos:
- Edição atual
- Edições anteriores

Apenas uma página está sendo prioritária para edições anteriores.

As outras, foram subdivididas para o que o visitante se interessa atualmente:
- Conhecer
- Se informar mais e,
- Se inscrever e se informar sobre esta etapa

Bom, daqui se tem estas divisões:
- **Conhecer** - ``index.html``
- **Se informar mais** - ``mais-informacoes.html``
- **Se inscrever** - ``ìnscricao.html`` e,
- **Edições anteriores** - ``edicoes-anteriores.html``

Em cada página, cada bloco que agrupa suas informações específicas, é uma ``<div>``  que está sendo identificada com classe, como por exemplo ``.main-ed-anteriores``.
![](https://github.com/filipeeleite/salaoanapolinodearte/blob/main/demo/exemplo_de_bloco.png)

O layout, onde cada bloco se posiciona e ocupa, no projeto está sendo declarado por meio de ``grid-areas``, alterando no ``.css``específico de cada página para se trocar a posição algum bloco.

Tem-se em consideração que as páginas reajam entre estas medidas:
- De 320 pixels a 640 pixels ---> ambiente "mobile"
- De 640 pixels para mais ---> ambiente "desktop"
