# Enquanto
As declarações enquanto no Pituguês operam de maneira semelhante à maioria das linguagens. O laço de repetição `enquanto` funciona com uma condição e um bloco de escopo, com o bloco de escopo continuando a executar enquanto a condição é avaliada como verdadeira. A verificação da verdade é feita antes da execução do bloco de escopo, o que significa que nenhuma execução do bloco de escopo é garantida.

O exemplo a seguir irá incrementar uma variável, dentro da estrutura `enquanto` e retornará o valor atual da variável entre as posições 0 e 3:
```
var num = 0
enquanto num < 3:
    imprima(num) # Retorna seu valor atual
    num = num + 1 # Incrementa o valor da variável
```

