Originalmente um dialeto de Égua chamado EguaP, [mas aparentemente abandonado pelo projeto original](https://github.com/eguatech/docs/commit/c1b6c17bc9b5d2df955e9586fc608ee0ae2f6dd7) e reimplementado em Delégua, Pituguês é um dialeto que tenta juntar qualidades das linguagens Delégua e [Python](https://www.python.org/).

Python, assim como Delégua, é uma linguagem de tipagem dinâmica ([Duck Typing](https://en.wikipedia.org/wiki/Duck_typing)), orientada a objetos e de propósito geral. Uma das características é o que chamamos de indentação significativa: a indentação não só deixa o código mais elegante e estruturado, como também é algo que a linguagem força por design para funcionar corretamente. O resultado é uma melhor legibilidade e organização do código.

Possui duas extensões de arquivo válidas para seu desenvolvimento:\
* `.pitugues`
* `.pitu`

As diferenças fundamentais entre Delégua e Pituguês são:

* Abertura de escopo: em Delégua, são utilizadas chaves para abertura e fechamento de escopo. Em Pituguês, a abertura de escopo é feita pelo sinal de dois-pontos e não há um símbolo de fechamento de escopo: ele é finalizado quando a indentação muda. Por exemplo:

`var a = 1`\
`se a > 0:`\
    `escreva('variável `a` é maior que zero. Incrementando...')`\
    `a = 10`\
`escreva(a)`