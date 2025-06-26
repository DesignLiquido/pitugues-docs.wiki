Assim como Delégua, Pituguês possui duas funções nativas para entrada e saída de dados:

* `escreva()` ou `imprima()`: usado para escrever uma variável ou literal na saída-padrão;
* `leia()`: usado para ler uma variável na entrada-padrão.

### `escreva()` ou `imprima()`
Ambos métodos têm a mesma finalidade de saída de dados e aceitam N argumentos.

```python
escreva(1) # Escreverá: 1
var a = 'Texto'
escreva(a) # Escreverá: Texto
imprima(a, 1, 2, 3) # Escreverá: Texto 1 2 3
```

### `leia()`
Para ler dados da entrada do usuário, você pode usar o método leia(), que aceita 0 ou 1 argumentos.

```python
var entrada = leia("Informe um texto: ")
imprima(entrada) # Retorna o valor inserido
```

O método `leia()` retorna apenas valores em texto.

Demonstração do método no Visual Studio Code:

![Demonstração do método no Visual Studio Code](https://github.com/user-attachments/assets/8a26b024-3eb9-4a6f-8e33-3994738522d5)


### Interpolação

Ambos os métodos suportam interpolação de texto:

#### `escreva()` ou `imprima()`

```python
var comidaFavorita = 'strogonoff'
escreva("Minha comida favorita é ${comidaFavorita}")
```

#### `leia()`

```python
var entrada = leia("Informe um texto: ")
imprima("Você informou: ${entrada}") # Retorna o valor inserido
```
