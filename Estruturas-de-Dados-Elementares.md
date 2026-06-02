# Variáveis

Variáveis podem ter seus valores alterados a qualquer momento do código e, assim como a Python, o Pituguês possui inferência de tipo.

Declaração de variável:

```python
a = "1"
a = "2"
imprima(a) # Escreve 2 na saída
```

# Atribuição múltipla

Pituguês suporta atribuição múltipla de variáveis, ou seja, várias variáveis podem ser declaradas na mesma linha:

```python
g, h, i = 10, "Olá Mundo", 15
imprima(g, h, i) # Escreve na saída -> 10 Olá Mundo 15
```

A quantidade de identificadores a esquerda tem que ser igual a quantidade de valores à direita, caso contrário é gerado erro na declaração das variáveis.

# Literais

Literais são todas e quaisquer construções que representam valores fixos no código. Por exemplo, números e textos são literais. Há outros exemplos, como vetores e dicionários, mencionados em suas respectivas seções.

# Tipos de dados

Pituguês trabalha com os seguintes tipos de dados:

- Texto
- Número
- Nulo
- Lógico, Binário ou Booleano
- Vetor
- Dicionário

## Texto

Variáveis do tipo texto são expressas com `" "` ou `' '`.

```python
texto = "abc"
texto2 = 'abc'
```

Por definição, variáveis e literais do tipo texto são vetores, ou seja, podem ter seus elementos acessados por um índice, que pode ser positivo ou negativo. Se positivo, a busca pelo valor é feita da esquerda para a direita (do primeiro elemento até o último). Se negativo, a busca é feita da direita para a esquerda (do último elemento até o primeiro):

```python
imprima("abc"[0]) # a
imprima(texto[-1]) # c
```

Caso a posição não exista, a linguagem devolverá um erro de execução.

## Concatenação de texto

É permitido concatenar textos em Pituguês usando os operadors `+` e/ou `,`:

```python
x = "Pituguês "
y = "é "
z = "demais!"

imprima(x + y + z) # Retornará "Pituguês é demais!"

x = "Pituguês"
y = "é"
z = "demais!"

imprima(x , y , z) # Retornará "Pituguês é demais!"
```

Obs.: embora ambas as formas retornem um resultado semelhante, quando usado a `,`, o espaçamento entre os textos é inferido; quando usado o `+`, precisamos incluir o espaçamento no texto.

## Interpolação de texto

Pituguês suporta interpolação de texto a partir do método `f-strings`.

Exemplo:

```python
minha_variavel = "Strogonoff"
imprima(f"Eu gosto de {minha_variavel}") # Escreverá "Eu gosto de Strogonoff"
```

## Métodos de texto

Todos os métodos de texto podem ser acessados colocando um ponto ao final da variável, constante ou literal de texto.

#### `aparar()`

```python
txt = "   meu texto com espaços no início e no fim       "`
imprima("|" + txt.aparar() + "|") # "|meu texto com espaços no início e no fim|"
```

#### `aparar_fim()`

```python
txt = "   meu texto com espaços no início e no fim       "
imprima("|" + txt.aparar_fim() + "|") # "|   meu texto com espaços no início e no fim|"
```

#### `aparar_inicio()`

```python
txt = "   meu texto com espaços no início e no fim       "
imprima("|" + txt.aparar_inicio() + "|") # "|meu texto com espaços no início e no fim       |"
```

#### `capitalizar()`

Transforma a primeira letra do texto em maiúscula e o restante em minúscula.

```python
t = "oLa mUnDo"
imprima(t.capitalizar()) # "Ola mundo"
```

#### `comeca_com(prefixo)`

Verifica se um texto começa com o prefixo especificado.

```python
mensagem = "Olá, bem-vindo ao meu mundo."
imprima(mensagem.comeca_com("Olá"))    # verdadeiro
imprima(mensagem.comeca_com("mundo"))  # falso
```

#### `concatenar()`

```python
t1 = "um"
t2 = "dois três"
imprima(t1.concatenar(t2)) # "umdois três"
```

#### `dividir()`

```python
txt = "um dois três"
imprima(txt.dividir(' ')) # ['um','dois','três']
```

#### `fatiar()`

```python
txt = "Um dois três quatro"
imprima(txt.fatiar(3, 7)) # "dois"
imprima(txt.fatiar(8, 12)) # "três"
imprima(txt.fatiar(8)) # "três quatro", ou seja, seleciona tudo da posição 8 até o final do texto.
```

#### `encontrar(subtexto, indiceInicio)`

Retorna o índice da primeira ocorrência do subtexto. Se não encontrar, retorna -1. O parâmetro `indiceInicio` pode ser usado para começar a busca em uma posição específica.

```python
txt = "um dois três"

imprima(txt.encontrar("dois"))    # 3
imprima(txt.encontrar("quatro"))  # -1
imprima(txt.encontrar("dois", 4)) # -1
```

#### `encontrar_ultimo(subtexto, indiceInicio)`

Retorna o índice da **última ocorrência** de um subtexto dentro do texto. Retorna **-1** caso o subtexto não seja encontrado. O parâmetro `indiceInicio` pode ser usado para começar a busca em uma posição específica.

```python
txt = "Mi casa, su casa."

imprima(txt.encontrar_ultimo("casa"))        # 12
imprima(txt.encontrar_ultimo("Mi"))          # 0
imprima(txt.encontrar_ultimo("nada"))        # -1
imprima(txt.encontrar_ultimo("casa", 10))    # 3
imprima(txt.encontrar_ultimo("casa", 2))     # -1
```

#### `formatar(...elementos)`

Formata valores com base em máscara de texto.

```python
imprima("{:.2f}".formatar(1.2345))           # "1.23"
imprima("{:05}".formatar(42))                # "00042"
imprima("{:x}".formatar(255))                # "ff"
imprima("{:b}".formatar(5))                  # "101"
```

#### `inclui()`

```python
txt = "um dois três"
imprima(txt.inclui("dois")) # verdadeiro
imprima(txt.inclui("quatro")) # falso
```

#### `maiusculo()`

```python
txt = "tudo em minúsculo"
imprima(txt.maiusculo()) # Imprimirá "TUDO EM MINÚSCULO"
```

#### `minusculo()`

```python
txt = "TUDO EM MAIÚSCULO"
imprima(txt.minusculo()) # Imprimirá "tudo em maiúsculo"
```

#### `particao(separador)` / `partição(separador)`

Divide o texto na primeira ocorrência do separador e retorna uma tupla com: o que vem antes, o separador e o que vem depois.

```python
txt = "Mi casa, su casa."
imprima(txt.particao(", "))    # ("Mi casa", ", ", "su casa.")
imprima(txt.partição(","))     # ("Mi casa", ",", " su casa.")
```

#### `substituir()`

```python
txt = "Eu gosto de caju"
imprima(txt.substituir("caju", "graviola")) # Resultado será "Eu gosto de graviola"
```

#### `substituir_tudo()`

Substitui **todas** as ocorrências do primeiro parâmetro pelo segundo (o `substituir()` substitui apenas a primeira).

```python
txt = "O rato roeu a roupa do rei de roma"
imprima(txt.substituir_tudo("r", "p")) # "O pato poeu a poupa do pei de poma"
```

#### `tamanho()`

Retorna o comprimento (número de caracteres) do texto.

```python
txt = "Um dois três quatro"
imprima(txt.tamanho())   # 19
```

#### `termina_com(sufixo)`

Verifica se um texto termina com o sufixo especificado.

```python
mensagem = "Olá, bem-vindo ao meu mundo."
imprima(mensagem.termina_com("."))           # verdadeiro
imprima(mensagem.termina_com("mundo"))       # falso
imprima(mensagem.termina_com("mundo."))      # verdadeiro
```

#### `tudo_maiusculo()`

Retorna `verdadeiro` se todos os caracteres alfabéticos estão em maiúsculo.

```python
t1 = "TUDO EM MAIÚSCULO"
t2 = "Tudo em Maiúsculo"
imprima(t1.tudo_maiusculo())   # verdadeiro
imprima(t2.tudo_maiusculo())   # falso
```

#### `tudo_minusculo()`

Retorna `verdadeiro` se todos os caracteres alfabéticos estão em minúsculo.

```python
t1 = "tudo em minúsculo"
t2 = "Tudo em Minúsculo"
imprima(t1.tudo_minusculo())   # verdadeiro
imprima(t2.tudo_minusculo())   # falso
```

## Número

Números são inteiros ou de ponto flutuante (com parte decimal). Por padrão, todos os números são armazenados como ponto flutuante.

```python
numero_inteiro = 3
numero_flutuante = 8.5
```

Normalmente, números carregam o tipo `número`, mas podem carregar também o tipo `inteiro` quando convertidos explicitamente para inteiro. O tipo `inteiro` é um subtipo de `número`.

### Métodos de número

#### `absoluto()`

Retorna a versão absoluta de um número, ou seja, seu valor sem sinal.

```python
valor = -5
imprima(valor.absoluto()) # 5
```

#### `arredondar(casasDecimais?)`

Arredonda um número para o inteiro mais próximo. Se `casasDecimais` for fornecido, arredonda para aquela quantidade de casas decimais.

```python
n = 2.4
imprima(n.arredondar()) # 2

x = 2.468
imprima(x.arredondar(2)) # 2.47
```

#### `arredondar_para_baixo()`

```python
valor = 5.7
imprima(valor.arredondar_para_baixo()) # 5
```

#### `arredondar_para_cima()`

```python
valor = 2.5
imprima(valor.arredondar_para_cima()) # 3
```

#### `formatar()`

Formata um número para o padrão brasileiro, com separador de milhar e vírgula como separador decimal.

```python
valor = 2.5
imprima(valor.formatar()) # 2,50
```

#### `raiz_quadrada()`

Calcula e retorna a raiz quadrada de um número.

```python
n = 25
imprima(n.raiz_quadrada()) # 5
```

#### `truncar()`

Retorna a parte inteira de um número, descartando as casas decimais sem arredondar.

```python
n = 2.99
imprima(n.truncar()) # 2
```

## Lógico

Tipo de variável que pode conter apenas dois valores: `verdadeiro `ou `falso`.

```python
variavel1 = verdadeiro
variavel0 = falso
```

## Vetor

Vetores são variáveis com capacidade de armazenar 0 ou mais valores. São úteis em ocasiões em que é necessário executar uma lógica com múltiplos valores.

A declaração de um vetor é semelhante a uma variável simples, com a diferença de que um número de valores deve ser informado entre colchetes, após o nome da variável.

Vetores são declarados com `[]` e seus elementos são separados por `,`.

```python
vetor = [1, "2"]
vetorVazio = []

imprima(vetorVazio) # Retorna o par de colchetes vazio
imprima([1, "2"][0]) # Retorna 1
imprima(vetor[2]) # Sem retorno e não interrompe a execução do código
```

Vetores podem ter valores de diferentes tipos e aumentam de tamanho dinamicamente, se necessário:

```python
vetor = [1, "2"]
vetor[2] = 3
imprima(vetor) # Retorna [1, '2', 3]
```

Caso uma nova posição no vetor seja maior que o tamanho, todas as posições entre o último elemento anterior e o novo último elemento são preenchidas com `null`:

```python
vetor = [1, "2"]
vetor[3] = 3
imprima(vetor) # retorna [1, '2', null, 3]
```

O índice usado para acessar um elemento de um vetor pode ser número inteiro zero, positivo ou negativo. Se for zero ou positivo, a posição a ser acessada conta a partir do primeiro elemento do vetor. Caso seja negativo, a posição a ser acessada conta a partir do último elemento do vetor.

```python
v = [10, 20, 30]

imprima(v[0])  # 10
imprima(v[-1]) # 30
```

### Métodos de vetor

#### `adicionar()`

```python
v = []
v.adicionar(7)
v.adicionar(5)
v.adicionar(3)
imprima(v) # Adiciona ao vetor os valores: [7, 5, 3]
```

#### `clonar()`

Cria e retorna uma cópia independente do vetor original. Útil quando é necessário modificar uma lista sem alterar a variável original.

```python
v1 = [1, 2, 3]
v2 = v1.clonar()
v2.adicionar(4)

imprima(v1) # [1, 2, 3]
imprima(v2) # [1, 2, 3, 4]
```

#### `concatenar()`

```python
v = [7, 5, 3]
imprima(v.concatenar([1, 2, 4])) # Resultado do vetor [7, 5, 3, 1, 2, 4]
```

#### `estender(iteravel)`

Adiciona todos os elementos de um vetor ou as chaves de um dicionário ao final do vetor atual.

```python
v = [1, 2, 3]
v.estender([4, 5])
imprima(v) # [1, 2, 3, 4, 5]
```

#### `fatiar()`

```python
v = [1, 2, 3, 4, 5]
imprima(v.fatiar(2, 4)) # Retorna os valores entre os índices 2 e 4: "[3, 4]"
imprima(v.fatiar(2)) # Retorna os valore a partir do índice 2: "[3, 4, 5]"
```

#### `contem()` ou `contém()`

```python
v = [1, 2, 3]
imprima(v.contem(2))  # Retorna o valor lógico 'verdadeiro'
imprima(v.contém(4))  # Retorna o valor lógico 'falso'
```

#### `indice(elemento)`

Retorna a posição (índice) da primeira ocorrência do elemento no vetor. Retorna `-1` se o elemento não for encontrado.

```python
v = ["maçã", "banana", "uva"]
imprima(v.indice("banana")) # 1
imprima(v.indice("abacaxi")) # -1
```

#### `inserir(indice, elemento)`

Insere um elemento em uma posição específica do vetor, deslocando os demais para a direita.

```python
v = [1, 2, 4, 5]
v.inserir(2, 3)
imprima(v) # [1, 2, 3, 4, 5]
```

#### `limpar()`

Remove todos os elementos do vetor, deixando-o vazio.

```python
v = [1, 2, 3]
v.limpar()
imprima(v) # []
```

#### `juntar()`

```python
v = [1, 2, 3]
imprima(v.juntar(':')) # "1:2:3"
```

#### `ordenar()`

A ordenação padrão é ascendente, ou seja, para o caso de números, a ordem fica do menor para o maior.

```python
v = [4, 2, 12, 5]
imprima(v.ordenar()) # Resultado: [2, 4, 5, 12]
```

Para o caso de textos, a ordenação é feita em ordem alfabética, caractere a caractere.

```python
v = ["aaa", "a", "aba", "abb", "abc"]
imprima(v.ordenar()) # Resultado: ["a", "aaa", "aba", "abb", "abc"]
```

`ordenar()` também aceita um argumento que descreve como a ordenação deve ser feita, através de uma função que retorna inteiros. O algoritmo é a ordenação bolha. Se o inteiro for maior que zero, os elementos devem ser trocados de lugar.

```python
numeros = [4, 2, 12, 8]
numeros.ordenar(
    funcao(a, b):
        retorna b - a
)
imprima(numeros) # Resultado: [12, 8, 4, 2]
```

#### `remover(elemento)`

```python
vetor = [1, 2, 3]
imprima(vetor.remover(2)) # Retorna [1, 3]
```

#### `remover_primeiro()`

```python
vetor = [1, 2, 3]
imprima(vetor.remover_primeiro()) # Retorna o valor: 1
```

#### `remover_todos(elemento)`

Remove todas as ocorrências de um elemento específico dentro do vetor.

```python
v = [1, 2, 3, 2, 4, 2]
v.remover_todos(2)
imprima(v) # [1, 3, 4]
```

#### `remover_ultimo()`

```python
vetor = [1, 2, 3]
imprima(vetor.remover_ultimo()) # Retorna o valor: 3
```

#### `somar()`

```python
vetor = [1, 2, 3]
imprima(vetor.somar()) # Resultado da soma: 6
```

#### `tamanho()`

```python
vetor = [1, 2, 3]
imprima(tamanho(vetor)) # Retorna o comprimento do vetor: 3
imprima(vetor.tamanho()) # Retorna o comprimento do vetor: 3
```

## Dicionário

Dicionários são estruturas que contêm uma chave de identificação única e um valor associado a ela: não existem dois elementos distintos em um dicionário com a mesma chave, mas duas chaves diferentes podem ter um mesmo valor.

```python
dicionario = {'chave':'valor'}
```

Chaves podem ser acessadas ou por literais de texto entre colchetes (dicionario['chave']) ou por ponto seguido pelo nome da chave (dicionario.chave).

```python
imprima(dicionario['chave']) # Retorna 'valor'
```

É possível alterar o valor referente a uma chave:

```python
dicionario['chave'] = 2
```

### Métodos de dicionário

#### `chaves()`

Retorna apenas as chaves existentes no dicionário.

```python
dicionario = {
    'chave1':'valor1',
    'chave2':'valor2',
    'chave3':'valor3'
    }

imprima(dicionario.chaves()) # Retorna ['chave1', 'chave2', 'chave3']
```

#### `contem()` ou `contém()`

Verifica a existência de uma chave ao retornar `verdadeiro` ou `falso`.

```python
dicionario = {
    'chave1':'valor1',
    'chave2':'valor2',
    'chave3':'valor3'
    }

imprima(dicionario.contem('chave1')) # Retorna 'verdadeiro'
imprima(dicionario.contém('chave4')) # Retorna 'falso'
```

#### `itens()`

Retorna um vetor contendo pares `[chave, valor]` de um dicionário.

```python
dicionario = {
    'chave1':'valor1',
    'chave2':'valor2'
    }

imprima(dicionario.itens()) # Retorna [['chave1', 'valor1'], ['chave2', 'valor2']]
```

#### `limpar()`

Remove todas as entradas do dicionário, deixando-o vazio.

```python
d = {'chave1': 'valor1', 'chave2': 'valor2'}
d.limpar()
imprima(d) # {}
```

#### `mesclar(outro)`

Copia todas as entradas do dicionário passado como parâmetro para o dicionário atual. Em caso de chaves duplicadas, os valores do parâmetro sobrescrevem os originais.

```python
d = {'chave1': 'valor1', 'chave2': 'valor2'}
d.mesclar({'chave2': 'novo', 'chave3': 'valor3'})
imprima(d) # {'chave1': 'valor1', 'chave2': 'novo', 'chave3': 'valor3'}
```

#### `obter(chave, padrao?)`

Retorna o valor associado à chave. Se a chave não existir, retorna o valor padrão (ou `nulo` se nenhum padrão for fornecido).

```python
d = {'chave1': 'valor1', 'chave2': 'valor2'}
imprima(d.obter('chave1', 0)) # valor1
imprima(d.obter('chave9', 0)) # 0
imprima(d.obter('chave9'))    # nulo
```

#### `popular(chave, padrao)`

Se a chave não existir no dicionário, insere-a com o valor padrão. Retorna o valor atual da chave.

```python
d = {'chave1': 'valor1'}
imprima(d.popular('chave1', 99)) # valor1 (chave já existia)
imprima(d.popular('chave2', 99)) # 99 (chave foi inserida)
imprima(d) # {'chave1': 'valor1', 'chave2': 99}
```

#### `remover()`

Remove a chave indicada:

```python
dicionario = {
    'chave1':'valor1',
    'chave2':'valor2',
    'chave3':'valor3'
    }

dicionario.remover('chave1')

imprima(dicionario) # Retorna {"chave2":"valor2","chave3":"valor3"}
```

#### `valores()`

Retorna apenas os valores contidos em cada chave do dicionário:

```python
dicionario = {
    'chave1':'valor1',
    'chave2':'valor2',
    'chave3':'valor3'
    }

imprima(dicionario.valores()) # Retorna ['valor1', 'valor2', 'valor3']
```

## Tupla

Tuplas são estruturas similares a vetores, porém imutáveis. São declaradas com `()` e seus elementos separados por `,`.

```python
pares = (2, 4, 6, 8, 10)
imprima(pares[0]) # 2
```

### Métodos de tupla

#### `juntar(separador?)`

Junta todos os elementos da tupla em um único texto, separados pelo separador fornecido. O separador padrão é vírgula.

```python
t = ("A", "B", "C")
imprima(t.juntar("-")) # "A-B-C"
imprima(t.juntar())    # "A,B,C"
```

## Nulo

Estrutura de dados vazia.

```python
variavel_nula = nulo
imprima(variavel_nula) # Retorna valor: nulo
```

## Comparação de Igualdade

Para que dois objetos sejam comparados como verdade, devem ser do mesmo tipo e do mesmo valor. Caso os objetos sejam de diferentes tipos, ainda que o valor seja semelhante, a comparação de igualdade resultará no valor falso.

Considere os seguintes exemplos:

```python
imprima(1 == 1) # Retorna: verdadeiro
imprima("1" == "1") # Retorna: verdadeiro
imprima(nulo == nulo) # Retorna: verdadeiro

imprima(1 == 2) # Retorna: falso
imprima('1' == '2') # Retorna: falso
imprima(1 == '1') # Retorna: falso
```
