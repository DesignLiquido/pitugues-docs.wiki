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

Declarações para usam 4 elementos: um inicializador, uma condição, um passo e um bloco de escopo. Não suporta repetições infinitas.

O inicializador é a primeira instrução executada no comando `para`, como no exemplo abaixo: `var i = 0`, é usada para definir um ponto inicial da execução, como declarar a variável a ser usada nos demais argumentos.

Logo após, é executada a condição que decide se o bloco de escopo continua a executar ou não: `i <- 1-`.

Por último, a etapa a ser executada após o bloco de escopo durante cada laço de repetição. Esta última etapa geralmente é um incremento, decremento ou atribuição de variável: `i = i + 1`.
```python
para var i = 0; i <= 10; i = i + 1:
    imprima(i)                         # Retornará os valores de 0 a 10.
```

## para cada ... [de|em] ...
Variação da instrução `para` que visita cada elemento de um vetor e, para cada elemento visitado, executa o laço de repetição com este elemento definido em uma variável. 
A sintaxe permite utilizar as palavras reservadas `de` ou `em`.
Por exemplo:
```python
var vetor = [1, 2, 3, 4]
para cada elemento em vetor:
    imprima(elemento)                 # Retornará os valores de 1 a 4.

```

# Interrupção de execução em laços de repetição

## `sustar`

Para todos os blocos de escopo de laços de repetição (ou seja, instruções `enquanto`, `fazer` e `para`), é possível a interrupção da execução do bloco de escopo por meio da palavra reservada `sustar`. Por exemplo:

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
para var i = 0; i < 5; i = i + 1:
    se i == 3:
        sustar
    imprima(i)
```

Teremos o retorno:

```python
0
1
2
```