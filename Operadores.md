Lista de operadores:

* `=` - Atribuição
* `**` - Exponenciação
* `*` - Multiplicação
* `/` - Divisão
* `+` - Adição
* `-` - Subtração
* `!` - Negação
* `%` - Resto da divisão (módulo)
* `&` – "E" bit a bit;
* `^` – "Ou exclusivo" bit a bit (xor);
* `|` – "Ou" bit a bit;
* `>=` – Maior ou igual que;
* `<=` – Menor ou igual que;
* `>` – Maior que;
* `<` – Menor que;
* `==` – Igual a;
* `!=` - Diferente de
* `em` – em;
* `e` – "E" lógico;
* `ou` – "Ou" lógico.

# Operador de atribuição

Usado para atribuir valores a variáveis. É representado pelo símbolo `=`.

Os operandos do lado esquerdo precisam ser variáveis. Os operandos do lado direito podem ser literais, variáveis, chamadas de função, operações matemáticas, etc.

```python
var numero
imprima(numero) # Exibe o valor "nulo"
numero = 1
imprima(numero) # Exibe o valor 1
```

Para atribuir múltiplos valores na mesma linha, separe os valores por vírgula.

```python
var a, b, c = 1, "valor texto", leia("Insira uma entrada: ")
```

# Operadores matemáticos
Também chamados de operadores aritméticos, implementam as operações básicas da matemática.

É possível realizar operações entre números inteiro e flutuantes.

## Adição

```python
imprima(2 + 2) # Retorna o valor 4
imprima(2 + 2.4) # Retorna o valor 4.4
```

## Subtração

```python
imprima(10 - 3)  # Retorna o valor 7
imprima(10.5 - 3)  # Retorna o valor 7.5
```

## Multiplicação 

```python
imprima(10 * 3) # Retorna o valor 30
imprima(10.5 * 3) # Retorna o valor 30.5
```

## Divisão

```python
imprima(100 / 5) # Retorna o valor 20
imprima(100.5 / 5) # Retorna o valor 20.1
```

## Resto da divisão (módulo)

```python
imprima(25 % 4)  # Retorna o valor 1
imprima(25.5 % 4)  # Retorna o valor 1.5
```

## Exponenciação (potência)

```python
imprima(2 ** 5)  # Retorna o valor 32
imprima(2.5 ** 5)  # Retorna o valor 97.65625
```

# Operadores lógicos

Pituguês inclui as seguintes palavras-chave para operações lógicas:

* `e` – Retorna `verdadeiro` se ambos os valores são verdadeiros. Caso contrário, retorna `falso`.
* `ou` – Retorna `verdadeiro` se um dos valores for verdadeiro. Caso contrário, retorna `falso`.

```python
imprima(verdadeiro e falso) # Retorna: falso
imprima(verdadeiro e verdadeiro) # Retorna: verdadeiro
imprima(falso e falso) # Retorna: falso

imprima(verdadeiro ou falso) # Retorna: verdadeiro
imprima(verdadeiro ou verdadeiro) # Retorna: verdadeiro
imprima(falso ou falso) # Retorna: falso
```

# Operadores de comparação

Operadores de comparação retornam sempre verdadeiro ou falso. Se os tipos de operandos são diferentes, para alguns operadores, Pituguês tenta resolver a comparação. Para outros, emite erro.

São operadores tolerantes com operandos de tipos diferentes:

* `==` – Igual a
* `!=` – Diferente de

Os operadores a seguir não são tolerantes com operandos de tipos diferentes e requerem que ambos os operandos sejam números:

* `>=` – Maior ou igual que;
* `<=` – Menor ou igual que;
* `> `– Maior que;
* `<` – Menor que.

## Igual a

```python
imprima(1 == 1) # Retorna verdadeiro
imprima(1 == 2) # Retorna falso
```

## Diferente de 
```python
imprima(1 != 1) # Retorna falso
imprima(1 != 2) # Retorna verdadeiro
```


## Maior que

```python
imprima(1 > 1) # Retorna falso
imprima(1 > 2) # Retorna falso
imprima(2 > 1) # Retorna verdadeiro
```

## Maior ou igual que

```python
imprima(1 >= 1) # Retorna verdadeiro
imprima(2 >= 1) # Retorna verdadeiro
imprima(1 >= 2) # Retorna falso
```

## Menor que

```python
imprima(1 < 1) # Retorna falso
imprima(1 < 2) # Retorna verdadeiro
imprima(2 < 1) # Retorna falso
```

## Menor ou igual que

```python
imprima(1 <= 1) # Retorna verdadeiro
imprima(1 <= 2) # Retorna verdadeiro
imprima(2 <= 1) # Retorna falso
```

# Avaliação de verdade em variáveis não lógicas

Todos os tipos de dados, exceto nulos e falsos, possuem valor lógico verdadeiro.

```python
1           # verdadeiro
verdadeiro  # verdadeiro
[]          # verdadeiro

1 == '1'    # falso (tipos diferentes)
nulo        # falso
falso       # falso
```

# Operadores de pertencimento

Pituguês implementa o operador `em`, que funciona da seguinte forma:

* Retorna `verdadeiro` se o valor da esquerda estiver incluído no valor da direita, caso o valor da direita seja um vetor. Caso contrário, retorna falso.
* Por definição, variáveis e literais de texto são vetores.

```python
imprima('b' em ['a']) # Retorna falso
imprima('b' em ['b']) # Retorna verdadeiro
imprima('b' em 'abc') # Retorna verdadeiro
```

Pode ser usado em vetores:
```python
var animais = ["cachorro", "gato", "tartaruga", "galinha"]

se "gato" em animais:
    imprima('sim')
```

# Operadores bit a bit

Esses operadores só podem ser usados com números inteiros. Caso números reais (de ponto flutuante) sejam usados, serão convertidos para números inteiros, arredondando a parte decimal sempre para baixo. O retorno de cada uma dessas operações é sempre um número inteiro.

## "&" bit a bit (and) – "E"

```python
imprima(8 & 2) # 1000 & 0010 = 0000, retorna 0
imprima(12 & 4) # 1100 & 0100 = 0100, retorna 4
imprima(77 & 13) # 1001101 & 0001101 = 0001101, retorna 13
```

## "|" bit a bit (or) – "Ou"

```python
imprima(8 | 1) # 1000 | 0001 = 1001, retorna 9
imprima(12 | 2) # 1010 | 0010 = 1010, retorna 12
```

## "^" bit a bit (xor) – "Ou exclusivo" 

```python
imprima(8 ^ 1) # 1000 ^ 0001 = 1001, retorna 9
imprima(15 ^ 0) # 1111 ^ 0000 = 1111, retorna 15
imprima(15 ^ 2) # 1111 ^ 0010 = 1101, retorna 13
```