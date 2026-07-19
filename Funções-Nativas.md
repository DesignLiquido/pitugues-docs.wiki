As funções a seguir existem nos dialetos Delégua e Pituguês, e são utilizadas com sintaxe equivalente, diferindo apenas na convenção de nomenclatura (camelCase no Delégua e snake_case no Pituguês).

# Aleatoriedade

Duas funções para valores numéricos aleatórios.

### `aleatorio()`

Retorna um número aleatório entre 0 e 1.

```python
numero_aleatorio = aleatorio()
imprima(numero_aleatorio)
```

### `aleatorio_entre(minimo, maximo)`

Retorna um número inteiro aleatório entre os valores passados para a função. O primeiro parâmetro é o número `mínimo` e o segundo é o `máximo`. O valor gerado aleatoriamente nunca será igual ao número máximo passado para a função: sempre será uma unidade a menos que o máximo.

```python
numero_aleatorio = aleatorio_entre(1, 9)
imprima(numero_aleatorio) # Retornará um valor entre 1 e 8.
```

# Conversões de tipo

### `inteiro(valorParaConverter)`

Converte um número com parte decimal, ou texto que não apresente letras, em um número inteiro.

```python
texto_para_inteiro = "111"
imprima(111 + inteiro(texto_para_inteiro)) # Resultado: 222
```

### `real(numero)`

Converte um número inteiro ou texto, que não apresente letras, em um número de ponto flutuante (ou seja, com parte decimal).

```python
texto_para_numero_flutuante = "504.69"
imprima(0.01 + real(texto_para_numero_flutuante)) # Resultado: 504.7
```

### `texto(valorParaConverter)`

Transforma valores quaisquer, seja qual for o tipo deles, em texto.

```python
numero_para_texto = 10
imprima(10 + texto(numero_para_texto)) # Concatena os valores. Resultado: 1010
```

# Conversões de estruturas

### `tupla(vetor)`

Converte um vetor em uma tupla.

```python
pares = [2, 4, 6, 8, 10]
imprima(tupla(pares)) # Retorna (2, 4, 6, 8, 10)
```

### `vetor(tupla)`

Converte uma tupla em um vetor.

```python
pares = (2, 4, 6, 8, 10)
imprima(vetor(pares)) # Retorna [2, 4, 6, 8, 10]
```

# Funções matemáticas

### `arredondar(numero, casasDecimais)`

Arredonda um número para a quantidade informada de casas decimais.

```python
numero = 3.141592
imprima(arredondar(numero, 2)) # Retorna 3.14
```

### `maximo(vetor)`

Retorna o maior valor presente no vetor.

```python
imprima(maximo([3, 9, 2])) # Retorna 9
```

### `minimo(vetor)`

Retorna o menor valor presente no vetor.

```python
imprima(minimo([3, 9, 2])) # Retorna 2
```

### `somar(vetor)`

Soma todos os valores numéricos do vetor.

```python
imprima(somar([1, 2, 3, 4])) # Retorna 10
```

# Funções sobre iteráveis

Iteráveis incluem estruturas como vetores, textos e outras coleções de dados.

## Busca e verificação

### `encontrar(vetor, funcaoPesquisa)`

Retorna o primeiro elemento do vetor que satisfaz a função recebida. Se nenhum elemento passar no teste, retorna `nulo`.

```python
numeros = [1, 2, 3, 4, 5]
pares = encontrar(numeros, funcao(n): n % 2 == 0)
imprima(pares) # Retorna 2
```

### `encontrar_indice(vetor, funcaoPesquisa)`
Retorna o índice do primeiro elemento do vetor que satisfaz a função recebida. Se nenhum elemento passar no teste, retorna `nulo`.

```python
frutas = ["maçã", "banana", "laranja"]
indice = encontrar_indice(frutas, funcao(f): f == "banana")
imprima(indice) # Retorna 1
```

### `encontrar_ultimo(vetor, funcaoPesquisa)`
Retorna o último elemento do vetor que satisfaz a função recebida. Se nenhum elemento passar no teste, retorna `nulo`.

```python
numeros = [2, 4, 6, 7, 9]
ultimoPar = encontrar_ultimo(numeros, funcao(n): n % 2 == 0)
imprima(ultimoPar) # Retorna 6
```

### `encontrar_ultimo_indice(vetor, funcaoPesquisa)`
Retorna o índice do último elemento do vetor que satisfaz a função recebida. Se nenhum elemento passar no teste, retorna `nulo`.

```python
numeros = [2, 4, 6, 7, 9]
ultimoParIndice = encontrar_ultimo_indice(numeros, funcao(n): n % 2 == 0)
imprima(ultimoParIndice) # Retorna 2
```

### `incluido(vetor, valor)`
Retorna `verdadeiro` se o valor estiver presente no vetor, e `falso` caso contrário.

```python
frutas = ["maçã", "banana", "laranja"]
imprima(incluido(frutas, "banana")) # Retorna verdadeiro
imprima(incluido(frutas, "uva")) # Retorna falso
```

### `algum(vetor, funcaoPesquisa)`

Retorna `verdadeiro` quando pelo menos um elemento do vetor satisfaz a função recebida. Se nenhum elemento passar no teste, retorna `falso`.

```python
numeros = [1, 2, 3, 4, 5]
temPar = algum(numeros, funcao(n): n % 2 == 0)
imprima(temPar) # Retorna verdadeiro
```

### `todos(iteravel)`
Retorna `verdadeiro` se todos os elementos do iterável forem considerados verdadeiros, e `falso` caso contrário.

```python
numeros = [1, 2, 3, 4, 5]
todosPositivos = todos(numeros)
imprima(todosPositivos) # Retorna verdadeiro
```

### `contar(iteravel, elemento)`
Retorna a quantidade de vezes que um elemento aparece em um iterável.

```python
numeros = [1, 2, 2, 3]

imprima(contar(numeros, 2))
# Retorna 2
```

## Transformação

### `mapear(vetor, funcaoMapeamento)`
Retorna um novo vetor, onde cada elemento é o resultado da aplicação da função recebida a cada elemento do vetor original.

```python
numeros = [1, 2, 3]
resultado = mapear(numeros, funcao(x): x * 2)
imprima(resultado) # Retorna [2, 4, 6]
```

### `filtrar_por(vetor, funcaoFiltragem)`
Retorna um novo vetor, contendo apenas os elementos do vetor original que satisfazem a função recebida.

```python
numeros = [1, 2, 3, 4, 5]
pares = filtrar_por(numeros, funcao(n): n % 2 == 0)
imprima(pares) # Retorna [2, 4]
```

### `reduzir(vetor, funcaoReducao, valorInicial)`
Aplica uma função a um acumulador e cada elemento do vetor para reduzi-lo a um único valor. O valor inicial é o valor do acumulador antes de processar o primeiro elemento do vetor.

```python
numeros = [1, 2, 3, 4]
resultado = reduzir(
    numeros,
    funcao(acumulado, atual): acumulado + atual,
    0
)
imprima(resultado) # Retorna 10
```

### `ordenar(vetor)`

Retorna um novo vetor, contendo os mesmos elementos do vetor original, mas ordenados em ordem crescente. Para textos, a ordenação é alfabética.

```python
vetor_nomes = ["Lucas", "Heictor", "Julio", "Brennus", "Arleson"]
imprima(ordenar(vetor_nomes)) 
# Saída: Arleson, Brennus, Heictor, Julio, Lucas

vetor_numeros = [1, 2, 6, 7, 3, 4]
imprima(ordenar(vetor_numeros)) 
# Saída: [1, 2, 3, 4, 6, 7]
```

### `combinar(primeiroIteravel, segundoIteravel)`

Combina dois iteráveis em um único vetor de tuplas. Cada tupla contém um elemento do primeiro iterável e o elemento correspondente do segundo. O resultado possui o tamanho do menor iterável.

```python
numeros = [1, 2]
letras = ["a", "b"]

resultado = combinar(numeros, letras)
imprima(resultado)

# Retorna [(1, "a"), (2, "b")]
```

### `inverter(iteravel)`

Retorna um novo iterável com a ordem dos elementos invertida.

```python
imprima(inverter([1, 2, 3]))
# Retorna [3, 2, 1]

imprima(inverter("pitugues"))
# Retorna "seugutip"
```

### `unico(iteravel)`

Retorna um novo vetor contendo apenas os elementos únicos do iterável, removendo valores duplicados.

```python
numeros = [1, 2, 2, 3]

imprima(unico(numeros))
# Retorna [1, 2, 3]
```

## Iteração

### `para_cada(vetor, funcaoFiltragem)`
Aplica a função recebida a cada elemento do vetor, sem retornar um novo vetor.

```python
nomes = ["Ana", "Bruno", "Carlos"]
para_cada(nomes, funcao(nome): imprima("Olá, " + nome + "!"))
# Saída:
# Olá, Ana!
# Olá, Bruno!
# Olá, Carlos!
```

### `enumerar(iteravel: iterável, inicio?: número)`
Retorna um vetor de dicionários contendo o índice e o valor de cada elemento do iterável.

```python
nomes = ["Ana", "Bruno", "Carlos"]

resultado = enumerar(nomes)
imprima(resultado)

# Retorna:
# [
#   { indice: 0, valor: "Ana" },
#   { indice: 1, valor: "Bruno" },
#   { indice: 2, valor: "Carlos" }
# ]
```

## Geração

### `intervalo(valorInicial, valorFinal?, valorPasso?)`
Gera um vetor de números, começando pelo `valorInicial`, e terminando antes do `valorFinal`, com um passo de `valorPasso` entre cada número. Se o `valorFinal` não for fornecido, o intervalo irá de 0 até o `valorInicial`. Se o `valorPasso` não for fornecido, ele será 1 por padrão.

```python
imprima(intervalo(5)) # Retorna [0, 1, 2, 3, 4]
imprima(intervalo(2, 7)) # Retorna [2, 3, 4, 5, 6]
imprima(intervalo(1, 10, 2)) # Retorna [1, 3, 5, 7, 9]
```

## Utilidades gerais

### `tamanho(objeto)`

Retorna o número de elementos que compõem um vetor.

```python
vetor = [1, 2, 3]
imprima(tamanho(vetor)) # Retorna o comprimento do vetor: 3

palavra = "pitugues"
imprima(tamanho(palavra)) # Retorna o comprimento do texto: 8
```