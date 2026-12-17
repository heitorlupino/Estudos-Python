# Módulo 13 - Funções em Python

Uma **função** é um bloco de código reutilizável criado para executar uma ação específica. Em vez de repetir o mesmo conjunto de instruções várias vezes, podemos definir o código uma vez e chamá-lo sempre que necessário.

As funções ajudam a:

- organizar o programa em partes menores;
- reutilizar código;
- facilitar a leitura e a manutenção;
- separar cada responsabilidade em uma operação bem definida.

## Estrutura básica

Uma função é definida com a palavra reservada `def`, seguida do nome da função e de parênteses:

```python
def nome_da_funcao():
    # instruções da função
    return valor_final
```

O corpo da função deve ficar indentado. A função só é executada quando é chamada pelo seu nome:

```python
def saudacao():
    print("Olá!")

saudacao()
```

Nesse exemplo, `saudacao` contém uma única ação e é executada quando aparece o comando `saudacao()`.

## Parâmetros e argumentos

As funções podem receber informações externas. Na definição da função, essas informações são declaradas como **parâmetros**:

```python
def cadastrar_produto(produto):
    produto = produto.casefold()
    return produto
```

Aqui, `produto` é o parâmetro da função. É uma variável que representa o dado recebido pela função.

Quando chamamos a função, o valor que passamos dentro dos parênteses é chamado de **argumento**:

```python
produto_cadastrado = cadastrar_produto("Arroz")
print(produto_cadastrado)  # arroz
```

Nesse exemplo:

- `produto` é o parâmetro, declarado em `def cadastrar_produto(produto):`;
- `"Arroz"` é o argumento, enviado na chamada `cadastrar_produto("Arroz")`;
- a função recebe `"Arroz"` e executa o processamento com esse valor.

Em resumo:

- **parâmetro** é o nome do dado recebido pela função;
- **argumento** é o valor efetivamente enviado ao chamar a função.

Uma função pode receber vários parâmetros, separados por vírgulas:

```python
def calcular_venda(produto, quantidade):
    print(f"Produto: {produto}")
    print(f"Quantidade vendida: {quantidade}")

calcular_venda("arroz", 10)
```

Os argumentos são associados aos parâmetros na ordem em que aparecem. No exemplo, `"arroz"` corresponde a `produto` e `10` corresponde a `quantidade`.

## Identificando bebidas alcoólicas

No exemplo de classificação dos produtos, usamos uma função com um parâmetro para verificar se um código de produto corresponde a uma bebida alcoólica:

```python
produtos = [
    "beb46275", "TFA23962", "TFA64715", "TFA69555",
    "TFA56743", "BSA45510", "BEB21365", "CAR75448"
]

def ehalcoolico(bebida):
    bebida = bebida.upper()
    if "BEB" in bebida:
        return True
    else:
        return False

for produto in produtos:
    if ehalcoolico(produto):
        print(
            "Enviar {} produto para setor de bebidas alcoolicas".format(produto)
        )
```

O conteúdo da função é executado da seguinte forma:

1. `bebida` é o parâmetro que recebe o código do produto.
2. `upper()` transforma o código em letras maiúsculas.
3. `if "BEB" in bebida` verifica se o texto contém `"BEB"`.
4. `return True` devolve verdadeiro quando o produto é identificado como alcoólico.
5. `return False` devolve falso nos demais casos.
6. No loop, `ehalcoolico(produto)` envia o item atual da lista como argumento.

Quando o argumento é `"beb46275"` ou `"BEB21365"`, a função:

- transforma o texto em `"BEB46275"` ou `"BEB21365"`;
- encontra `"BEB"` no conteúdo;
- devolve `True`;
- faz o `if` externo do loop executar a mensagem de envio.

Esse exemplo mostra como uma função pode encapsular uma regra de decisão e fornecer um resultado que será usado por outra parte do programa.

## Funções que executam uma ação

Uma função pode receber dados digitados pelo usuário, processar esses dados e mostrar o resultado na tela.

```python
def cadastrar_produto():
    produto = input("Digite o nome do produto que deseja cadastrar")
    produto = produto.casefold()
    print("Produto {} cadastrado com sucesso".format(produto))

for i in range(3):
    cadastrar_produto()
```

O que acontece nesse código:

1. `def cadastrar_produto():` cria a função.
2. `input()` solicita o nome do produto ao usuário.
3. `casefold()` transforma o texto em letras minúsculas.
4. `print()` informa que o produto foi cadastrado.
5. `for i in range(3)` chama a função três vezes.

Nesse caso, o resultado da função é apresentado diretamente por `print()`. A função não precisa enviar o produto processado para uma variável externa.

## Retorno de valores com `return`

Nem toda função precisa apenas imprimir algo. Uma função pode processar um valor e **devolver** esse valor para o lugar de onde foi chamada. Isso é feito com `return`.

```python
def nome_da_funcao():
    return valor_final
```

Ao executar `return`, a função termina e o valor indicado é enviado para o código que a chamou.

```python
def cadastrar_produto():
    produto = input("Digite o nome do produto que deseja cadastrar")
    produto = produto.casefold()
    produto = produto.strip()
    return produto

variavel_produto = cadastrar_produto()
print(variavel_produto)
```

Neste exemplo:

- `casefold()` converte o texto para letras minúsculas;
- `strip()` remove espaços antes e depois do texto;
- `return produto` devolve o produto já tratado;
- `variavel_produto = cadastrar_produto()` guarda o valor retornado na variável;
- `print(variavel_produto)` mostra o valor armazenado.

Por exemplo, se o usuário digitar `  FEIJÃO  `:

```python
produto = "  FEIJÃO  "
produto = produto.casefold()
# produto agora é "  feijão  "

produto = produto.strip()
# produto agora é "feijão"

return produto
```

## Diferença entre `print()` e `return`

| `print()` | `return` |
|---|---|
| Mostra uma informação na tela | Devolve um valor para o programa |
| Não necessariamente disponibiliza o valor para outra parte do código | Permite guardar o resultado em uma variável |
| Usado para comunicar o resultado ao usuário | Usado para continuar processando o resultado |

Exemplo com impressão:

```python
def cadastrar_produto():
    produto = input("Produto: ")
    print(produto.casefold())
```

Exemplo com retorno:

```python
def cadastrar_produto():
    produto = input("Produto: ")
    return produto.casefold()

produto_cadastrado = cadastrar_produto()
print(f"O produto é {produto_cadastrado}")
```

O segundo exemplo permite que o valor seja reutilizado em mais uma etapa do programa.

## A função pode ser chamada várias vezes

As funções evitam repetir operações dentro do programa:

```python
def cadastrar_produto():
    produto = input("Digite o nome do produto")
    produto = produto.casefold()
    produto = produto.strip()
    return produto

primeiro_produto = cadastrar_produto()
segundo_produto = cadastrar_produto()

print(primeiro_produto)
print(segundo_produto)
```

Também podemos combinar uma função com estruturas de repetição aprendidas anteriormente:

```python
produtos = []

def cadastrar_produto():
    produto = input("Digite o nome do produto")
    return produto.casefold().strip()

for i in range(3):
    produtos.append(cadastrar_produto())

print(produtos)
```

Neste exemplo, a função é chamada três vezes, e o resultado de cada chamada é colocado em uma lista.

## Forma geral de uma função

Uma função pode ser organizada nesta sequência:

```python
def nome_da_funcao():
    # 1. recebe ou cria os dados
    # 2. processa os dados
    # 3. mostra ou devolve o resultado
    return resultado
```

O `return` é opcional. Quando não existe, a função executa suas ações e termina sem entregar um valor explícito. Tecnicamente, nesse caso ela retorna `None`.

```python
def mostrar_mensagem():
    print("Cadastro concluído")

resultado = mostrar_mensagem()
print(resultado)  # None
```

## Resumo do módulo

- Uma função é um bloco de código que realiza uma ação específica.
- Funções são criadas com `def`.
- O código da função fica indentado abaixo da definição.
- Para executar a função, escrevemos seu nome seguido de parênteses.
- Um parâmetro é declarado na definição da função e representa o dado que ela receberá.
- Um argumento é o valor enviado durante a chamada da função.
- Uma função pode receber vários parâmetros.
- Parâmetros posicionais são associados aos argumentos na ordem em que aparecem.
- Uma função pode receber o valor de cada item de uma lista e processá-lo dentro de um loop.
- `print()` apenas mostra o resultado na tela.
- `return` devolve o resultado para o ponto em que a função foi chamada.
- O valor devolvido por `return` pode ser guardado em uma variável.
- `casefold()` transforma o texto em letras minúsculas.
- `strip()` remove espaços no início e no final do texto.
- Funções podem ser reutilizadas dentro de loops e integradas a listas, como parte de um programa maior.
