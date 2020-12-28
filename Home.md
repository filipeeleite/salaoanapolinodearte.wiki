![Logo-Salao](https://github.com/filipeeleite/salaoanapolinodearte/blob/main-js/demo/logo%20Standard.png)

# Saudações!

Bem vindo à wiki do projeto do site do Salão Anapolino de Arte!

Aqui está sendo abordado sobre a organização do site, como tudo está sendo planejado e construído, inclusive suas informações técnicas.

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

### 1.2 Páginas estáticas destas divisões:
- [``index.html``](https://salaoanapolinodearte.netlify.app/) > Apresentação da edição atual e informações
- [``mais-informacoes.html``](https://salaoanapolinodearte.netlify.app/mais-informacoes.html) > Página complementar à inicial
- [``ìnscricao.html``](https://salaoanapolinodearte.netlify.app/inscricao.html) > Página de inscrição: Introdução ao processo e o sistema de inscrição em si
- [``edicoes-anteriores.html``](https://salaoanapolinodearte.netlify.app/edicoes-anteriores.html) > Histórico das edições, Link p/ todos os catálogos anteriores (.pdf)

#### Conexão entre estas páginas no site:
![](https://github.com/filipeeleite/salaoanapolinodearte/blob/main-js/demo/Conexao%20entre%20as%20paginas.jpg)

### 1.3. Divisões Internas nas páginas (subdivisões)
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


### 3. Folhas de estilo:
> Comuns a todas as páginas:
- [header.css](/css/header.css) > Regras de estilo referentes ao menu no topo
- [tipografia.css](/css/tipografia.css) > Tipografia do site todo
- [main.css](/css/main.css) > Design e funcionalidade geral da aplicação, grid do main
- [footer.css](/css/footer.css) > Design e funcionalidades do footer
   
#### 3.1 Folhas de estilo específicas:
- [index.css](/css/index.css) > Página Inicial (e seu grid template areas)
- [mais-informacoes.css](/css/mais-informacoes.css) > Página Mais Informações (e seu grid template areas)
- [Inscrever.css](/css/inscrever.css) > Página Inscrever (e seu grid template areas)
- [edicoes-anteriores.css](/css/edicoes-anteriores.css) > Página Edições Anteriores
- [grid-areas-ed-anteriores.css](/css/grid-areas-ed-anteriores.css) > Grids da página Edições Anteriores

- [icones.css](/css/icones.css) > Animações e hover dos ícones de catálogos e arquivos