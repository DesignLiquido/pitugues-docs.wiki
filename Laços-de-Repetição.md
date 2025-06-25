# Enquanto
As declarações enquanto no Pituguês operam de maneira semelhante à maioria das linguagens. O laço de repetição `enquanto` funciona com uma condição e um bloco de escopo, com o bloco de escopo continuando a executar enquanto a condição é avaliada como verdadeira. A verificação da verdade é feita antes da execução do bloco de escopo, o que significa que nenhuma execução do bloco de escopo é garantida.

O exemplo a seguir irá retornar o valor da variável, depois será incrementada, verificará se a condoção é atendida e irá retornar o novo valor variável entre as posições 0 e 3:
```
var num = 0
enquanto num < 3:
    imprima(num) # Retorna seu valor atual: 0, 1, 2
    num = num + 1 # Incrementa o valor da variável
```

# Fazer ... enquanto
A instrução `fazer ... enquanto` atua de maneira semelhante à maioria de outras linguagens de programação: a palavra-chave fazer é declarada, seguida por um bloco de escopo com as instruções a serem repetidas, uma palavra-chave enquanto e, em seguida, uma condição entre parênteses.\
Diferente da instrução `enquanto`, o teste da condição para decidir se o bloco de escopo continua a executar é feito após cada execução do bloco de escopo, o que significa que é garantido que o bloco de escopo execute pelo menos uma vez.\
Neste exemplo a variável será retornada, incrementada e, por última, será verificada se seu valor atual está entre 0 e 3 para depois retornar o novo valor:
```
var num = 0
fazer:
    imprima(num)
    num = num + 1
enquanto num < 3
```

# Para
