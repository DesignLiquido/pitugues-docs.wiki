Funções são blocos de código que podem ou não devolver um valor ao final de sua execução.

# Funções com nome

Funções com nome podem ser declaradas usando a palavra-chave `funcao `(ou `função`), seguida de um nome de função, uma lista de argumentos dentro de parênteses, sendo cada elemento separado por vírgula, e, por fim, um bloco de escopo aninhado e indentado no corpo da função após `:`.

```python
função escreva_olá_mundo():
    imprima("Olá, Mundo!")

escreva_olá_mundo()
```

## Argumentos e parâmetros 

Argumentos são variáveis ou constantes, obrigatórias ou opcionais, que são passadas na chamada da função. A passagem é por valor, ou seja, os valores dessas variáveis ou constantes são copiadas para o escopo da função. Variáveis ou constantes copiadas a partir de argumentos são chamadas de parâmetros.

```python
função cumprimentar(nome):   # Declaração nomeada da função com parâmetro a receber
    imprima("Olá, ${nome}")  # Interpolação de texto com o parâmetro

cumprimentar("Meu Nome")     # Invocação da função com o argumento a ser utilizado pelo parâmetro
```

Deve retornar:

```python
"Olá, Meu Nome"
```

### Mais de um parâmetro

O tipo do parâmetro é inferido pela linguagem.

#### Exemplo de cálculo passando vários parâmetros:

```python
função somar_com_varios_parametros(a, b, c):
    imprima(a + b + c)

somar_com_varios_parametros(1, 1, 1) # Retorna o valor 3
```

#### Exemplo de concatenação e interpolação passando vários parâmetros

```python
função concatenar_com_varios_parametros(t1, t2, t3):
    imprima(t1 + t2 + 'o ${t3}')

concatenar_com_varios_parametros('Você está ', 'aprendendo ', 'Pituguês!') # Retornará: "Você está aprendendo o Pituguês!"
```

#### Exemplo com parâmetros de difentes tipos

```python
função parametros_em_texto_e_numero(nome, ano_atual, ano_de_nascimento): 
    imprima('Sou ${nome} e tenho ' + (ano_atual - ano_de_nascimento) + ' anos')

parametros_em_texto_e_numero('Pituguês', 2025, 2020) # Retornará: "Sou Pituguês e tenho 5 anos"
```

#### Vetor como parâmetro:

```python
função vetor_como_argumento(vetor):
    imprima(vetor)

vetor_como_argumento([1, 2, 3]) # Retornará: [1, 2, 3]
```

### Encapsulamento de valores com `*` em funções
Pituguês aceita encapsular e receber diversos valores como parâmetro após indicar o operador `*`.
```python
função encapsulando_valores(*argumentos):
    imprima(argumentos)


encapsulando_valores(1, 2, 3) # Retornará um vetor com o valor: [1, 2, 3]
```

## Função com retorno

São funções que podem devolver valores, como no exemplo abaixo:

```python
funcao funcao_com_retorno():
    retorna "Este é o retorno da função!"

var retorno_da_funcao = funcao_com_retorno()  # Atribuímos a função a uma variável
imprima(retorno_da_funcao)                    # Retornamos a variável em uma função imprima/escreva e será exibido o texto inserido no retorna
``` 

### Suporte a funções de ordem superior

Funções podem ser atribuídas a variáveis ou constantes.

```python
var multiplicacaoPorDois = funcao(a):
                                retorna(a * 2)

var resultado = multiplicacaoPorDois(5)

imprima(resultado) # Resultado: 10
```

### Retorno de valores e interrupção de execução

O `retorna` também pode ser usado para interrupção de execução:

```python
função retorna_causando_interrupção():
    imprima('O primeiro comando é executado')
    retorna
    imprima('Segundo comando não é executado')
```

Ao atribuirmos a função a uma variável, teremos:

```python
var teste = retorna_causando_interrupção()
```

Escreverá na saída padrão:

```python
'O primeiro comando é executado'
```

Ao chamarmos a variável em um métdo `imprima/escreva`:

```python
imprima(teste) # Será retonado 'nulo'
```

## Função sem retorno

Funções que não devolvem valores, podemos apenas invocá-las:

```python
funcao funcao_sem_retorno():
    imprima("Este é o resultado da função sem retorno!")

funcao_sem_retorno()                           # Basta invocar a função para executá-la
```

## Recursividade

Também pode ser usada quantas vezes for necessário dentro de uma função. Por exemplo, uma implementação do cálculo da [sequência de Fibonacci](https://pt.wikipedia.org/wiki/Sequ%C3%AAncia_de_Fibonacci) pode ser implementada da seguinte forma:

```python
funcao fibonacci(n):
    se n == 0:
        retorna 0

    se n == 1:
        retorna 1
    
    var n1 = n - 1
    var n2 = n - 2
    var f1 = fibonacci(n1)
    var f2 = fibonacci(n2)
    retorna f1 + f2

imprima(fibonacci(6))   # Retornará o valor 8
```