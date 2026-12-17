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
- `print()` apenas mostra o resultado na tela.
- `return` devolve o resultado para o ponto em que a função foi chamada.
- O valor devolvido por `return` pode ser guardado em uma variável.
- `casefold()` transforma o texto em letras minúsculas.
- `strip()` remove espaços no início e no final do texto.
- Funções podem ser reutilizadas dentro de loops e integradas a listas, como parte de um programa maior.
