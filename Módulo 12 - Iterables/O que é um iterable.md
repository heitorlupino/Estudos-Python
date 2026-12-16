# O que é um iterable?

Um **iterable** (iterável) é uma estrutura que permite percorrer seus elementos um de cada vez, por exemplo, usando um loop `for`. Assim, podemos realizar uma ação para cada item sem precisar acessar cada posição manualmente.

No material deste módulo, aparecem estes exemplos:

- **Listas:** o loop percorre cada produto.
- **Strings:** o loop percorre cada caractere do texto.
- **Tuplas:** assim como nas listas, o loop percorre cada produto. Lembrando que tuplas são imutáveis, você não consegue adicionar, remover ou alterar diretamente os elementos dela!
- **Dicionários:** por padrão, o loop percorre as chaves. Podemos usar cada chave para consultar o valor correspondente.

## Exemplos

```python
produtos = ["iphone", "samsung galaxy", "ps5"]

for produto in produtos:
    print(produto)
```

Nesse exemplo, `produto` recebe cada elemento da lista, um de cada vez.

```python
texto = "lira@gmail.com"

for caractere in texto:
    print(caractere)
```

Como uma string também é iterável, o loop imprime um caractere por vez.

```python
vendas = {"iphone": 15000, "ps5": 14300}

for produto in vendas:
    print(f"{produto}: {vendas[produto]} unidades")
```

Ao percorrer o dicionário, `produto` recebe cada chave. Com essa chave, acessamos o valor associado em `vendas`.

Em resumo, ao encontrar o termo **iterable** no Python, pense em algo cujos elementos podem ser percorridos — como uma lista de itens — para fazer uma ação com cada um deles.

## `range`: um iterável de números

`range` cria uma sequência de números inteiros que pode ser percorrida com `for`. Ela é útil quando precisamos repetir uma ação um número determinado de vezes ou percorrer índices.

As formas mais usadas são:

```python
range(fim)                 # começa em 0
range(inicio, fim)         # começa em inicio
range(inicio, fim, passo)  # avança de passo em passo
```

O valor de `fim` **não entra** na sequência. Por exemplo:

```python
for numero in range(1, 5):
    print(numero)
```

Esse loop imprime `1`, `2`, `3` e `4`. Já `range(0, 1000, 10)` percorre os números de 0 a 990, avançando de 10 em 10.

## Exemplos e formas recomendadas

### Repetir uma ação um número de vezes

Se não precisamos do número do loop, podemos usar `_` para indicar que ele não será usado:

```python
for _ in range(3):
    print("Olá!")
```

### Percorrer uma lista

Quando só precisamos dos valores, a forma mais simples é iterar diretamente pela lista:

```python
produtos = ["arroz", "feijão", "macarrão"]

for produto in produtos:
    print(produto)
```

Isso costuma ser mais claro do que usar `range(len(produtos))` e buscar cada item pelo índice.

### Usar o índice junto com o valor

Quando precisamos do número da posição, `enumerate` é mais legível do que criar um `range` e acessar a lista manualmente:

```python
produtos = ["arroz", "feijão", "macarrão"]

for indice, produto in enumerate(produtos):
    print(f"{indice}: {produto}")
```

Por padrão, os índices começam em 0. Para começar em 1, use `enumerate(produtos, start=1)`.

### Percorrer duas listas relacionadas

No exemplo de produtos e estoque da aula, as listas são paralelas. `zip` associa os elementos correspondentes sem precisar controlar índices:

```python
produtos = ["arroz", "feijão", "macarrão"]
estoque = [50, 100, 20]

for produto, quantidade in zip(produtos, estoque):
    print(f"{produto}: {quantidade} unidades em estoque")
```

Se precisarmos especificamente dos índices, `range` funciona; use `len` para não fixar manualmente o tamanho da lista:

```python
for indice in range(len(produtos)):
    print(f"{produtos[indice]}: {estoque[indice]} unidades em estoque")
```

### Selecionar uma faixa de posições

No exemplo da aula, os funcionários da classe B ocupam as posições de índice 3 até 17. O fim de `range` é exclusivo, então `range(3, 18)` percorre exatamente esses índices. Como as listas são paralelas, podemos expressar essa seleção com fatias e `zip`:

```python
funcionarios_classe_b = funcionarios[3:18]
vendas_classe_b = vendas[3:18]

for funcionario, quantidade in zip(funcionarios_classe_b, vendas_classe_b):
    print(f"{funcionario}: fez {quantidade} vendas")
```

Em geral, prefira percorrer valores diretamente, use `enumerate` quando também precisar do índice e `zip` para combinar listas correspondentes. Use `range` diretamente quando o objetivo for gerar números ou quando realmente precisar trabalhar com índices.

## `set`: um iterável de valores únicos

Um `set` (conjunto) guarda valores sem duplicatas e não mantém uma ordem fixa. É útil, por exemplo, para descobrir quantos clientes diferentes aparecem em uma lista de registros.

```python
produtos = {"arroz", "feijao", "macarrao", "atum", "azeite"}

for produto in produtos:
    print(produto)
```

Assim como as outras estruturas deste módulo, um `set` pode ser percorrido com `for`. Como não tem ordem fixa, não conte com os elementos sendo exibidos na mesma ordem em todas as execuções.

### Remover duplicatas e contar valores únicos

Ao converter uma lista em `set`, os valores repetidos são eliminados:

```python
ids_clientes = ["cliente-01", "cliente-02", "cliente-01", "cliente-03"]
ids_unicos = set(ids_clientes)

print(ids_unicos)
print(f"Temos {len(ids_unicos)} clientes")
```

O resultado contém três clientes únicos. Se o objetivo for apenas contar valores distintos, também podemos escrever diretamente:

```python
quantidade_clientes = len(set(ids_clientes))
print(f"Temos {quantidade_clientes} clientes")
```

Evite transformar o `set` de volta em lista se só precisa da contagem. Se precisar da lista de valores únicos, `list(set(ids_clientes))` funciona, mas a ordem não será preservada.

Se for necessário remover duplicatas **mantendo a ordem original**, use `dict.fromkeys`:

```python
ids_unicos_em_ordem = list(dict.fromkeys(ids_clientes))
print(ids_unicos_em_ordem)
```
