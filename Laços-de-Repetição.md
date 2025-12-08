# Enquanto

As declarações `enquanto` no Pituguês operam de maneira semelhante à maioria das linguagens. O laço de repetição `enquanto` funciona com uma condição e um bloco de escopo, com o bloco de escopo continuando a executar enquanto a condição é avaliada como verdadeira. A verificação da verdade é feita antes da execução do bloco de escopo, o que significa que nenhuma execução do bloco de escopo é garantida.

O exemplo a seguir irá retornar o valor da variável, depois será incrementada, verificará se a condoção é atendida e irá retornar o novo valor variável entre as posições 0 e 3:

```python
var contador = 0
enquanto contador < 3:
    imprima(contador) # Retorna seu valor atual: 0, 1, 2
    contador = contador + 1 # Incrementa o valor da variável
```

# Fazer ... enquanto

A instrução `fazer ... enquanto` atua de maneira semelhante à maioria de outras linguagens de programação: a palavra-chave fazer é declarada, seguida por um bloco de escopo com as instruções a serem repetidas, uma palavra-chave enquanto e, em seguida, uma condição entre parênteses.

Diferente da instrução `enquanto`, o teste da condição para decidir se o bloco de escopo continua a executar é feito após cada execução do bloco de escopo, o que significa que é garantido que o bloco de escopo execute pelo menos uma vez.

Neste exemplo a variável será retornada, incrementada e, por última, será verificada se seu valor atual está entre 0 e 3 para depois retornar o novo valor:

```python
var contador = 0
fazer:
    imprima(contador)
    contador = contador + 1
enquanto contador < 3
```

# Para
## para cada ... [de|em] ...
Percorre cada elemento de um vetor e, para cada elemento visitado, executa o laço de repetição com este elemento definido em uma variável. 
A sintaxe permite utilizar as palavras reservadas `de` ou `em`.
Por exemplo:
```python
var vetor = [1, 2, 3, 4]
para cada elemento em vetor:
    imprima(elemento)                 # Retornará os valores de 1 a 4.

```

Em Pituguês, dados do tipo `texto` são vetores e podem ser percorridos por laços de repetição:
```python
var valor_textual = 'texto'

para cada i em valor_textual:
    imprima(i)
```
Deverá retornar:
```python
t
e
x
t
o
```

# Interrupção de execução em laços de repetição

## `sustar` ou `quebrar`

Para todos os blocos de escopo de laços de repetição (ou seja, instruções `enquanto`, `fazer` e `para`), é possível a interrupção da execução do bloco de escopo por meio da palavra reservada `sustar` ou `quebrar`. Por exemplo:

```python
var contador = 0
enquanto verdadeiro:
    escreva(contador)
    contador = contador + 1
    se contador >= 10:
        sustar # Interromperá a execução quando o valor do contador chegar ao número 9
```

Ou seja:

```python
0
1
2
3
4
5
6
7
8
9
```

Exemplo em um `para`:

```python
var vetor = [1, 2, 3, 4]
para cada i em vetor:
    se i == 3:
        quebrar
    imprima(i)
```

Teremos o retorno:

```python
1
2
```