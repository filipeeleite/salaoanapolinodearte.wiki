![Logo-Salao](https://github.com/filipeeleite/salaoanapolinodearte/blob/main-js/demo/logo%20Standard.png)

# Saudações!

Bem vindo à wiki do projeto do site do Salão Anapolino de Arte!

Aqui está sendo abordado sobre a organização do site, como tudo está sendo planejado e construído, inclusive suas informações técnicas.

***
# Índice:
- [1. Organização](#1-organiza%C3%A7%C3%A3o)
- [1.1. Divisões Principais do Site](#11-divis%C3%B5es-principais-do-site)
- [1.2. Páginas estáticas e sua conexões](#12-p%C3%A1ginas-est%C3%A1ticas-destas-divis%C3%B5es-e-suas-conex%C3%B5es)
- [1.3. Header - conexões entre as páginas](#13-header---conex%C3%B5es-entre-as-p%C3%A1ginas)
- [1.4. Divisões internas nas páginas](#14-divis%C3%B5es-internas-nas-p%C3%A1ginas-subdivis%C3%B5es)
- [2. Espaços disponíveis para as páginas](#2-espa%C3%A7os-dispon%C3%ADveis-para-as-p%C3%A1ginas)
- [3. Folhas de estilo](#3-folhas-de-estilo--css-)
- [3.1. Folhas de estilo específicas](#31-folhas-de-estilo-espec%C3%ADficas)
***
# Panorama Geral:
![](https://dl.dropbox.com/s/jm9zh9d6ia01mo3/mobile%20e%20desktop.jpg)

## 1) Organização:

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

### 1.1. Divisões principais do site

Bom, daqui se tem estas divisões:
> Edição atual:
- **Conhecer** - ``index.html``
- **Se informar mais** - ``mais-informacoes.html``
- **Se inscrever** - ``ìnscricao.html`` e,
> Edições anteriores:
- **Edições anteriores** - ``edicoes-anteriores.html``

### 1.2 Páginas estáticas destas divisões e suas conexões:

![](https://github.com/filipeeleite/salaoanapolinodearte/blob/main-js/demo/Conexao%20entre%20as%20paginas.jpg)

### 1.3 Header - Conexões entre as páginas:

![](https://github.com/filipeeleite/salaoanapolinodearte/blob/main-js/demo/readme_1%20-%20conexao%20entras%20paginas.jpg)

### 1.4. Divisões Internas nas páginas (subdivisões)
Em cada página, cada bloco que agrupa suas informações específicas, é uma ``<div>``  que está sendo identificada com uma classe, como por exemplo ``.main-ed-anteriores``.

![](https://github.com/filipeeleite/salaoanapolinodearte/blob/main/demo/exemplo_de_bloco.png)

Onde cada bloco se posiciona e ocupa, no projeto está sendo declarado por meio de ``grid-areas``, alterando no ``.css``específico de cada página para se trocar a posição de algum bloco.

Segue abaixo todas as ``classes`` e suas ``grid-areas``:
```==== index.html:
<main>
 └.main-grid
   └.main-texto                     -> main-texto
   └.main-equipe-tecnica            -> main-equipe-tecnica

==== mais-informacoes.html:
<main>
 └.main-grid
   └.main-info                      -> main-info
   └.main-calendario                -> main-calendario
   └.main-sobregaleria              -> main-sobregaleria
   └.main-publicacoes               -> main-publicacoes

==== inscricao.html:
<main>
 └.main-grid
   └.main-inscricao-etapa1          -> main-inscricao-etapa1
   └.main-downloads                 -> main-downloads

==== edicoes-anteriores.html
<main>
 └.main-grid                        -> main-ed-anteriores
   └.main-ed-anteriores
     └<section>
       └.grid-ed-ant-section-24     -> grid-ed-ant-section-24
     └<section>
       └.grid-ed-ant-section-23     -> grid-ed-ant-section-23
     └<section>
       └.grid-ed-ant-section-22     -> grid-ed-ant-section-22
     └<section>
       └.grid-ed-ant-section-21     -> grid-ed-ant-section-21
     └<section>
       └.grid-ed-ant-section-20     -> grid-ed-ant-section-20
     └<section>
       └.grid-ed-ant-section-19     -> grid-ed-ant-section-19
 ```
### 2. Espaços disponíveis para as páginas:
Tem-se em consideração que as páginas reajam entre estas medidas:
- De 320 pixels a 640 pixels ---> ambiente "mobile"
- De 640 pixels para mais ---> ambiente "desktop"


### 3. Folhas de estilo ( /css/ ):
> Comuns a todas as páginas:
- ``header.css`` > Regras de estilo referentes ao menu no topo
- ``tipografia.css``: > Tipografia presente em todo site, seu estilo padrão.
O estilo específico em cada página está declarado no começo do ``.css`` da página em questão.
- ``main.css`` > Layout dos elementos e funcionalidade geral da aplicação, e ``grid-areas`` geral
- ``footer.css`` > Design e funcionalidades do rodapé (logomarcas)
   
#### 3.1 Folhas de estilo específicas:
- ``index.css`` > ,Layout específico da página (e ``grid-areas``)
- ``mais-informacoes.css`` > Layout específico da página (e ``grid-areas``)
- ``Inscrever.css`` > Layout específico da página (e ``grid-areas``)
- ``edicoes-anteriores.css`` > Página Edições Anteriores
- ``grid-areas-ed-anteriores.css`` > Layout específico das seções na página Edições Anteriores (``grid-areas``)

- ``icones.css`` > Animações e hover dos ícones de catálogos e arquivos