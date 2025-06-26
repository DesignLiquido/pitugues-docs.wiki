# `se` – `senão se` – `senão`

Pituguês fornece instruções `se`, `senão se` e `senão` para um fluxo condicional.

```python
se '1' == '1':
    imprima(verdadeiro)
```

Instruções `senão se` e `senão `são opcionais, e devem ser anexadas a uma instrução `se`. Cada declaração é seguida por um bloco de escopo que é executado de acordo com a condição da declaração.

O bloco de escopo de uma instrução `se` é executado se a condição for avaliada como verdadeira. Caso contrário, quaisquer instruções `senão se` anexadas serão avaliadas na ordem fornecida e, se qualquer uma dessas condições for avaliada como verdadeira, seus blocos de escopo serão executados.

Se a instrução `se` não for executada, e nenhuma instrução `senão se` também não for, o bloco `senão` será executado, se fornecido.

```python
var num = 2

se num == 1:
    imprima('O número é 1')
senão se num == 2:
    imprima('O número é 2') # Retornará este resultado
senao: # `senão` e `senao` são igualmente aceitos
    imprima('Sem valor correspondente') 
```

Caso a variável `num` seja atribuída a um valor não contemplado nas condicionais, será retornado o bloco `senão`:

```python
var num = 3

se num == 1:
    imprima('O número é 1')
senao se num == 2:
    imprima('O número é 2')
senão:
    imprima('Sem valor correspondente') # Retornará este resultado
```

# `escolha` e `caso`
As instruções `escolha` e `caso` são uma alternativa mais concisa quando compara-se com "`se, senao se, senao`", permitindo encadear várias instruções condicionais para comparações através de apenas uma variável. A sintaxe requer um valor (que é comparado a cada caso), blocos de `caso` e um bloco `padrão` (ou `padrao`), que é opcional. No início da escolha, o valor é avaliado e comparado ao valor de cada expressão `caso`. Se os valores foram iguais, o bloco de escopo do caso em questão é executado.

Exemplo 1:

```python
escolha 1:
    caso "1":
        imprima('Opção 1')
    caso 1: # Executará este bloco
        imprima('Opção 2') 
    padrão:
        imprima('Sem opção correspondente')
```

Exemplo 2:

```python
escolha 2:
    caso "1":
        imprima('Opção 1')
    caso 1:
        imprima('Opção 2') 
    padrao: # Executará este bloco
        imprima('Sem opção correspondente') 
        imprima('Cada bloco pode conter mais de uma instrução')
```