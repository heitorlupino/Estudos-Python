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

## Mais de um parâmetro e formas de passar argumentos

Uma função pode receber dois ou mais parâmetros para realizar uma classificação ou processamento com base em diferentes informações:

```python
def eh_da_categoria(produto, cod_categoria):
    produto = produto.upper()
    if cod_categoria in produto:
        return True
    else:
        return False
```

Existem duas formas principais de enviar os argumentos em uma chamada:

### Argumentos posicionais

Os valores são associados aos parâmetros pela posição:

```python
eh_da_categoria("BEB21365", "BEB")
```

Nesse caso:

- `"BEB21365"` é associado ao parâmetro `produto`;
- `"BEB"` é associado ao parâmetro `cod_categoria`.

### Argumentos por nome

Os valores são associados explicitamente pelo nome dos parâmetros:

```python
eh_da_categoria(produto="BEB21365", cod_categoria="BEB")
```

Os argumentos por nome tornam a chamada mais clara e permitem enviar os parâmetros em outra ordem:

```python
eh_da_categoria(cod_categoria="BSA", produto="BSA45510")
```

Podemos usar os dois formatos em um mesmo programa. Por exemplo, podemos posicionar o produto atual em uma lista e usar o código da categoria como argumento nomeado:

```python
produtos = ["BSA45510", "BEB21365", "BSA62419"]

for produto in produtos:
    if eh_da_categoria(produto, cod_categoria="BEB"):
        print("Enviar {} para bebidas alcoólicas".format(produto))
    elif eh_da_categoria(produto=produto, cod_categoria="BSA"):
        print("Enviar {} para bebidas não alcoólicas".format(produto))
```

As funções devem ser definidas antes de serem usadas. É uma boa prática deixar todas as definições no início do código e separar os blocos com uma ou duas linhas em branco.

## Exemplos de tipos de parâmetros

Funções e métodos de Python podem exigir diferentes tipos de argumentos:

| Operação | Argumentos |
|---|---|
| `cod_produto.upper()` | Não possui parâmetros |
| `vendas_ano.extend(vendas_novdez)` | Recebe uma lista obrigatória por posição |
| `vendas_ano.sort(reverse=True)` | Recebe parâmetros por nome, como `reverse` |
| `eh_da_categoria(bebida, cod_categoria)` | Recebe dois parâmetros posicionais obrigatórios |

O método `upper()` não recebe argumentos porque transforma o próprio texto:

```python
cod_produto = "beb12304"
print(cod_produto.upper())  # BEB12304
```

O método `extend()` recebe obrigatoriamente uma lista, tupla ou outro iterável com os itens que serão adicionados ao final da lista atual:

```python
vendas_ano = [100, 200, 50, 90, 240, 300, 55, 10, 789, 60]
vendas_novdez = [500, 1555]

vendas_ano.extend(vendas_novdez)
print(vendas_ano)
```

O resultado será:

```python
[100, 200, 50, 90, 240, 300, 55, 10, 789, 60, 500, 1555]
```

O método `sort()` organiza os elementos da lista. Quando usamos `reverse=True`, a ordenação é feita do maior para o menor:

```python
vendas_ano.sort(reverse=True)
print(vendas_ano)
```

O resultado será:

```python
[1555, 789, 500, 300, 240, 200, 100, 90, 60, 55, 50, 10]
```

Uma função criada pelo programador pode exigir parâmetros próprios. No exemplo abaixo, os dois parâmetros são obrigatórios e são normalmente enviados por posição:

```python
def eh_da_categoria(bebida, cod_categoria):
    bebida = bebida.upper()
    return cod_categoria in bebida
```

A quantidade e o formato dos argumentos dependem da definição de cada função ou método. Sempre devemos consultar quais parâmetros são obrigatórios, opcionais ou aceitos por nome.

## Separador de argumentos em `print()`

Quando `print()` recebe vários valores, eles são separados por um espaço por padrão. Podemos usar o parâmetro `sep` para mudar esse separador:

```python
qtde_produtos = len(produtos)

print(
    "Quantidade total de produtos:",
    qtde_produtos,
    "texto2",
    "texto3",
    sep="\n"
)
```

O resultado será mostrado em linhas diferentes:

```text
Quantidade total de produtos:
3
texto2
texto3
```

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

## Valores padrão para argumentos

Um parâmetro pode ter um **valor padrão** definido na própria criação da função. Nesse caso, o argumento é opcional: quando ele não é enviado na chamada, Python usa o valor padrão.

A estrutura é:

```python
def nome_da_funcao(argumento=valor_padrao):
    # processamento
    return resultado
```

Por exemplo, o método `sort()` de uma lista possui o argumento opcional `reverse`, cujo padrão é `False`. Assim, a lista é ordenada em ordem crescente sem a necessidade de informar esse argumento:

```python
produtos = ["apple tv", "mac", "iphone x", "iPad"]

produtos.sort()
print(produtos)
```

Para ordenar em ordem decrescente, basta alterar o valor do argumento `reverse`:

```python
produtos.sort(reverse=True)
print(produtos)
```

Uma função criada pelo programador também pode definir valores padrão:

```python
def padronizar_codigos(lista_codigos, padrao="m"):
    for i, item in enumerate(lista_codigos):
        item = item.replace("  ", " ")
        item = item.strip()
        if padrao == "m":
            item = item.casefold()
        elif padrao == "M":
            item = item.upper()
        lista_codigos[i] = item
    return lista_codigos
```

Nesse exemplo:

- `lista_codigos` é obrigatório;
- `padrao` é opcional e recebe `"m"` como valor padrão;
- `"m"` padroniza os códigos para letras minúsculas;
- `"M"` padroniza os códigos para letras maiúsculas.

Podemos usar o valor padrão ou informar outro valor:

```python
cod_produtos = [" ABC12 ", "abc34", "AbC37"]

padronizar_codigos(cod_produtos)
print(cod_produtos)
# ["abc12", "abc34", "abc37"]

padronizar_codigos(cod_produtos, padrao="M")
print(cod_produtos)
# ["ABC12", "ABC34", "ABC37"]
```

No exemplo acima, a função modifica os itens da lista recebida e também devolve essa mesma lista com `return`. Como a lista é atualizada dentro da função, o valor pode ser exibido tanto pela própria lista quanto pela chamada da função.

## Mais sobre o `return`

O `return` pode devolver praticamente qualquer tipo de objeto: números, textos, valores booleanos, listas, tuplas, dicionários e outros objetos.

### Retornando números

```python
def minha_soma(num1, num2, num3):
    return num1 + num2 + num3

resultado = minha_soma(10, 20, 30)
print(resultado)  # 60
```

### Retornando textos

```python
def padronizar_texto(texto):
    texto = texto.casefold()
    texto = texto.replace("  ", " ")
    texto = texto.strip()
    return texto

print(padronizar_texto("  PRODUTO  "))
# produto
```

### Retornando valores booleanos

```python
def bateu_meta(vendas, meta):
    if vendas >= meta:
        return True
    else:
        return False

print(bateu_meta(850, 800))  # True
print(bateu_meta(750, 800))  # False
```

### Retornando uma lista

Uma função pode criar ou modificar uma estrutura de dados e devolvê-la com `return`:

```python
def filtrar_lista_texto(lista, pedaco_texto):
    lista_filtrada = []
    for item in lista:
        if pedaco_texto in item:
            lista_filtrada.append(item)
    return lista_filtrada

lista_textos = [
    "lira@gmail.com",
    "zezinho@hotmail.com",
    "joao@gmail.com",
    "alon@gmail.com"
]

lista = filtrar_lista_texto(lista_textos, "gmail")
print(lista)
```

O resultado será:

```python
["lira@gmail.com", "joao@gmail.com", "alon@gmail.com"]
```

Quando o trecho `pedaco_texto in item` for verdadeiro, o texto completo é acrescentado à `lista_filtrada`. Ao final, `return` devolve a nova lista.

## Quando o `return` é executado

Quando `return` é executado, ele devolve o valor indicado e encerra imediatamente a função. Isso ocorre mesmo que o `return` esteja dentro de um loop:

```python
def encontrar(lista, valor):
    for item in lista:
        if item == valor:
            return item
    return None
```

No exemplo acima:

- quando o valor é encontrado, `return item` termina a função naquele instante;
- os itens posteriores da lista não são percorridos;
- se o valor não for encontrado, o loop termina e `return None` é executado.

## Retornando mais de uma informação

Uma função pode devolver vários valores ao mesmo tempo. Quando usamos vários valores separados por vírgulas após `return`, Python os reúne em uma tupla:

```python
def operacoes_basicas(num1, num2):
    soma = num1 + num2
    diferenca = num1 - num2
    multiplicacao = num1 * num2
    divisao = num1 / num2
    return soma, diferenca, multiplicacao, divisao
```

A chamada da função devolve uma tupla:

```python
resultado = operacoes_basicas(10, 2)
print(resultado)
# (12, 8, 20, 5.0)
```

Também podemos distribuir os valores da tupla em variáveis diferentes. Esse processo é chamado de desempacotamento:

```python
soma, diferenca, multiplicacao, divisao = operacoes_basicas(10, 2)

print(soma)          # 12
print(diferenca)     # 8
print(multiplicacao) # 20
print(divisao)       # 5.0
```

Na atribuição acima, cada variável recebe o valor correspondente à posição do resultado:

1. `soma` recebe o primeiro valor;
2. `diferenca` recebe o segundo valor;
3. `multiplicacao` recebe o terceiro valor;
4. `divisao` recebe o quarto valor.

É importante informar uma quantidade de variáveis compatível com a quantidade de valores retornados.

### Exemplo: separação de dados para treino e teste

Em ciência de dados e inteligência artificial, listas de dados geralmente são divididas em um conjunto de treino e outro de teste. Uma função pode receber duas listas e o percentual destinado aos dados de teste:

```python
def separar_listas(lista_valores, lista_atributos, fator=0.1):
    qtde_valores = len(lista_valores)

    if qtde_valores != len(lista_atributos):
        print("Lista de valores e lista de atributos têm tamanhos diferentes")
        return

    indice = int(qtde_valores - qtde_valores * fator)

    lista_valores_treino = lista_valores[:indice]
    lista_valores_teste = lista_valores[indice:]
    lista_atributos_treino = lista_atributos[:indice]
    lista_atributos_teste = lista_atributos[indice:]

    return (
        lista_valores_treino,
        lista_atributos_treino,
        lista_valores_teste,
        lista_atributos_teste
    )
```

Os valores podem ser armazenados separadamente ao chamar a função:

```python
y_treino, x_treino, y_teste, x_teste = separar_listas(
    precos_imoveis,
    tamanho_imoveis
)
```

Nesse exemplo:

- `y_treino` contém os preços usados no treinamento;
- `x_treino` contém os tamanhos usados no treinamento;
- `y_teste` contém os preços usados no teste;
- `x_teste` contém os tamanhos usados no teste;
- `fator=0.1` indica que 10% dos dados serão reservados para teste.

Os elementos são separados pelo índice calculado. Os primeiros elementos formam os dados de treino, e os elementos finais formam os dados de teste.

## Exercícios práticos com funções

Os arquivos de exercícios aplicam os conceitos vistos no módulo em situações de negócio. Os exemplos abaixo mostram a estrutura geral da solução, sem reproduzir todas as grandes bases de dados usadas nos notebooks.

### Cálculo da carga tributária

O exercício recebe o preço de venda, o custo e o lucro de um produto. Como o preço menos o custo não corresponde ao lucro indicado, o imposto é calculado pela diferença entre esses valores:

```python
def carga_tributaria(preco, custo, lucro):
    imposto = preco - custo - lucro
    carga = imposto / preco
    return carga

preco = 1500
custo = 400
lucro = 800

print("A carga tributária foi de {:.1%}".format(
    carga_tributaria(preco, custo, lucro)
))
```

Nesse caso:

- `preco - custo - lucro` identifica o valor referente ao imposto;
- dividir o imposto pelo preço calcula a carga tributária em forma decimal;
- a formatação `{:.1%}` apresenta o resultado como porcentagem com uma casa decimal.

### Cálculo do percentual de Stockout

O percentual de Stockout considera somente vendas concluídas e vendas perdidas por falta de estoque. Cancelamentos por outros motivos não entram no cálculo:

```python
def calculo_stockout(dicionario_vendas):
    numerador = 0
    denominador = 0

    for venda in dicionario_vendas:
        valor, status, motivo = dicionario_vendas[venda]

        if status == "Concluído":
            denominador += valor
        elif status == "Cancelado" and motivo == "Estoque em Falta":
            denominador += valor
            numerador += valor

    return numerador / denominador
```

A fórmula aplicada é:

```text
Stockout = valor perdido por falta de estoque
           / (valor vendido + valor perdido por falta de estoque)
```

Cada venda pode ser armazenada em uma tupla contendo:

1. o valor da venda;
2. o status, como `"Concluído"` ou `"Cancelado"`;
3. o motivo do cancelamento, que pode ser `"Estoque em Falta"` ou outro motivo.

### Identificação de clientes inadimplentes

Uma função pode receber uma lista de clientes e retornar os CPFs dos inadimplentes. Neste exercício, o cliente é considerado inadimplente quando o valor devido é maior que R$ 1.000 e a dívida existe há mais de 20 dias:

```python
def clientes_inadimplentes(lista_devedores):
    lista_inadimplentes = []

    for cliente in lista_devedores:
        cpf, valor, dias = cliente
        if valor > 1000 and dias > 20:
            lista_inadimplentes.append(cpf)

    return lista_inadimplentes
```

As informações de cada cliente são recebidas em uma tupla:

```python
(cpf, valor_devido, quantidade_de_dias)
```

O desempacotamento separa esses dados em três variáveis dentro do loop. Somente clientes que atendem às duas condições são acrescentados à lista devolvida pela função.

### Percentual e lista de vendedores que bateram a meta

Uma função pode analisar um dicionário de vendedores e vendas e retornar dois resultados:

```python
def calculo_meta(meta, vendas):
    bateram_meta = []

    for vendedor in vendas:
        if vendas[vendedor] >= meta:
            bateram_meta.append(vendedor)

    percentual = len(bateram_meta) / len(vendas)
    return percentual, bateram_meta
```

Exemplo de uso:

```python
meta = 10000
vendas = {
    "João": 15000,
    "Julia": 27000,
    "Marcus": 9900,
    "Maria": 3750,
    "Ana": 10300,
    "Alon": 7870,
}

percentual, vendedores = calculo_meta(meta, vendas)
print("{:.1%}".format(percentual))
print(vendedores)
```

Os resultados são recebidos por desempacotamento:

```python
percentual, vendedores = calculo_meta(meta, vendas)
```

Nesse exercício:

- `percentual` representa a fração da equipe que atingiu a meta;
- `vendedores` é uma lista com os nomes dos vendedores que atingiram ou ultrapassaram a meta;
- `>=` inclui um vendedor que vendeu exatamente o valor da meta;
- a quantidade de elementos da lista é usada para calcular o percentual sobre o total de vendedores.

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

## Docstrings e Annotations

As **Docstrings** e **Annotations** são recursos usados principalmente para organizar e documentar funções. Elas ajudam outras pessoas a entender o código e também facilitam o uso de uma função criada semanas, meses ou anos antes.

Uma **Docstring** descreve:

- o que a função faz;
- quais argumentos ela recebe;
- o significado de cada argumento;
- o que ela retorna.

Uma **Annotation** informa os tipos esperados dos argumentos e o tipo do valor retornado pela função.

### Estrutura de uma Docstring

Uma Docstring pode ser escrita logo após a definição da função, entre três aspas simples ou três aspas duplas:

```python
def minha_funcao(arg1, arg2):
    """O que a função faz.

    Parameters:
        arg1 (int): o que é o argumento 1
        arg2 (str): o que é o argumento 2

    Returns:
        resultado (str): o que a função retorna como resposta
    """

    # código da função
    ...
```

Exemplo de Docstring em uma função que soma três números inteiros:

```python
def minha_soma(num1, num2, num3):
    """Faz a soma de três números inteiros e devolve um inteiro como resposta.

    Parameters:
        num1 (int): primeiro número a ser somado
        num2 (int): segundo número a ser somado
        num3 (int): terceiro número a ser somado

    Returns:
        soma (int): valor da soma dos três números fornecidos
    """

    return num1 + num2 + num3
```

Nesse exemplo:

- `Parameters` apresenta cada argumento recebido pela função;
- o tipo entre parênteses indica a natureza esperada de cada argumento;
- `Returns` descreve o resultado devolvido pela função;
- a descrição facilita o entendimento e a manutenção do código.

### Estrutura de uma Annotation

As Annotations são colocadas junto aos parâmetros e ao valor de retorno da definição da função:

```python
def minha_funcao(arg1: tipo_do_argumento,
                 arg2: outro_tipo) -> tipo_do_retorno:
    # código da função
    ...
```

Exemplo com três números inteiros:

```python
def minha_soma(num1: int, num2: int, num3: int) -> int:
    return num1 + num2 + num3
```

Nesse código:

- `num1: int`, `num2: int` e `num3: int` indicam que os argumentos devem ser inteiros;
- `-> int` indica que a função retorna um inteiro;
- as Annotations documentam os tipos, mas não alteram automaticamente o comportamento da função em tempo de execução.

Docstrings e Annotations podem ser usadas juntas para fornecer uma documentação completa da função:

```python
def minha_soma(num1: int, num2: int, num3: int) -> int:
    """Faz a soma de três números inteiros.

    Parameters:
        num1 (int): primeiro número a ser somado
        num2 (int): segundo número a ser somado
        num3 (int): terceiro número a ser somado

    Returns:
        int: soma dos três números
    """

    return num1 + num2 + num3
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
- Argumentos por nome são associados pelo nome do parâmetro e podem aparecer em qualquer ordem.
- Uma função deve ser definida antes de ser chamada.
- O parâmetro `sep` de `print()` define o texto colocado entre os valores impressos.
- Métodos como `upper()` podem não exigir argumentos.
- Métodos como `extend()` podem exigir um iterável obrigatório.
- Parâmetros keyword-only, como `reverse=True` em `sort()`, devem ser enviados pelo nome.
- Funções próprias podem exigir dois ou mais parâmetros posicionais obrigatórios.
- Uma função pode receber o valor de cada item de uma lista e processá-lo dentro de um loop.
- `print()` apenas mostra o resultado na tela.
- `return` devolve o resultado para o ponto em que a função foi chamada.
- O valor devolvido por `return` pode ser guardado em uma variável.
- `casefold()` transforma o texto em letras minúsculas.
- `strip()` remove espaços no início e no final do texto.
- Funções podem ser reutilizadas dentro de loops e integradas a listas, como parte de um programa maior.
- Um parâmetro pode receber um valor padrão na definição da função.
- Argumentos com valor padrão são opcionais na chamada da função.
- Quando o argumento não é informado, Python utiliza o valor padrão configurado.
- Argumentos padrão podem ser substituídos informando outro valor na chamada.
- `sort(reverse=False)` é o comportamento padrão de `sort()`: a lista é ordenada em ordem crescente.
- `sort(reverse=True)` altera o comportamento padrão e ordena em ordem decrescente.
- `return` pode devolver números, textos, booleanos, listas, tuplas, dicionários e outros objetos.
- Uma função pode criar uma nova lista durante um loop e devolvê-la ao final com `return`.
- Quando `return` é executado, a função termina imediatamente, inclusive quando está dentro de um loop.
- `return None` pode indicar explicitamente que não houve resultado.
- Uma função pode retornar vários valores separados por vírgulas.
- Vários valores retornados por uma função formam uma tupla.
- O desempacotamento distribui os valores retornados em variáveis diferentes.
- O número de variáveis deve ser compatível com o número de valores da tupla.
- Retornos múltiplos podem ser usados para separar dados em conjuntos de treino e teste.
- Em exercícios práticos, funções podem calcular indicadores de negócio a partir de listas e dicionários.
- Para calcular uma carga tributária, o imposto pode ser obtido pela diferença entre preço, custo e lucro.
- O percentual de Stockout considera o valor vendido e o valor perdido apenas por falta de estoque.
- Funções podem percorrer tuplas e dicionários, desempacotar seus dados e criar novas listas com os resultados.
- Clientes podem ser filtrados por mais de uma condição, como valor devido acima de R$ 1.000 e dívida com mais de 20 dias.
- Uma função pode retornar a lista de vendedores que atingiram a meta e o percentual da equipe que atingiu esse objetivo.
- A comparação `>=` permite incluir quem vendeu exatamente o valor da meta.
- Docstrings e Annotations ajudam a documentar e organizar funções.
- Uma Docstring descreve o objetivo da função, seus argumentos e seu retorno.
- `Parameters` descreve os argumentos recebidos pela função.
- `Returns` descreve o valor devolvido pela função.
- Annotations indicam os tipos dos argumentos e do retorno.
- Em `def minha_soma(num1: int, num2: int, num3: int) -> int`, os argumentos e o retorno são indicados como inteiros.
- Annotations são documentação de tipos e não convertem nem validam automaticamente os valores recebidos pela função.
