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

### `numero(valorParaConverter)`

Converte um número inteiro, ou texto que não apresente letras, em um número, seja ele com parte decimal ou não.

```python
texto_para_numero = "111"
imprima(111 + número(texto_para_numero)) # Resultado: 222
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

# Funções para vetores

### `ordenar(vetor)`

Fornece a função `ordenar()` para realizar a ordenação dos valores em ordem crescente. Esta função só aceita vetores.

```python
vetor_nomes = ["Lucas", "Heictor", "Julio", "Brennus", "Arleson"]
imprima(ordenar(vetor_nomes)) # Saída: Arleson, Brennus, Heictor, Julio, Lucas

vetor_numeros = [1, 2, 6, 7, 3, 4]
imprima(ordenar(vetor_numeros)) # Saída: [1, 2, 3, 4, 6, 7]
```

### `tamanho(objeto)`

Retorna o número de elementos que compõem um vetor.

```python
vetor = [1, 2, 3]
imprima(tamanho(vetor)) # Retorna o comprimento do vetor: 3

palavra = "pitugues"
imprima(tamanho(palavra)) # Retorna o comprimento do texto: 8
```

### `algum(vetor, funcaoPesquisa)`

Retorna `verdadeiro` quando pelo menos um elemento do vetor satisfaz a função recebida. Se nenhum elemento passar no teste, retorna `falso`.

```python
numeros = [1, 2, 3, 4, 5]
temPar = algum(numeros, funcao(n): n % 2 == 0)

imprima(temPar) # Retorna verdadeiro
```