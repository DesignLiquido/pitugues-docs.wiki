# Classes
Pituguês suporta orientação a objetos.

## Criação de Classe 
### Construtor e instanciando um objeto de uma classe
Após declarar a palavra reservada 'classe', declarar seu nome, adicionar os dois pontos e, abaixo, desenvolvê-la respeitando a indentação. 

Também há o método `construtor()` para inicialização dos objetos quando instanciados.
```python
classe Teste:
   construtor():
       imprima('Classe instanciada!')

var instanciar_classe_teste = Teste() # Irá retornar o texto "Classe instanciada!"
```

### Isto
Dentro de cada instância de método, existe a palavra reservada `isto`, que representa a própria instância da classe, ou o objeto propriamente dito.
```python
classe Teste:
    construtor():
        imprima(isto)

var teste = Teste()  # Retornará "<objeto nome=Teste />"
```



### Herança
Podemos criar classes descendentes a partir de uma classe ancestral, em que a classe filha herda e possui permissão de acesso às mesmas características, propriedades e elementos da classe mãe, ao mesmo tempo que permite inclusão de novos elementos nela.

Sua sintaxe é inspirada na linguagem Python em que, para indicar a classe a ser herdada, envolvemos o nome da classe mãe, entre parênteses, ao lado da declaração da classe filha.
```python
classe Animal:
    função correr():
        imprima('Correndo Loucamente')

classe Cachorro(Animal):
    função latir():
        imprima('Au Au Au Au')

var nomeDoCachorro  = Cachorro()
nomeDoCachorro.latir()    # Função desenvolvida na classe filha que retornará o texto "Au Au Au Au"
nomeDoCachorro.correr()   # Função desenvolvida na classe mãe, mas chamada pela filha e retornará o texto "Correndo Loucamente"
```
### Declaração `super()`
Declaração que permite a uma classe filha ter acesso às propriedades da classe mãe.
```python
classe Procurando:
    construtor():
        imprima('Amigo, onde está você?')

classe Amigo(Procurando):
    construtor():
        super()
        imprima('Amigo, estou aqui!')

var amigo = Amigo()  
# Através da instância da classe filha, serão retornados ambos valores textuais "Amigo, onde está você?", da classe mãe, e "Amigo, estou aqui!", da classe filha.
```
