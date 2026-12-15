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
