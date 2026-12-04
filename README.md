# LeetCode 179 — Largest Number

## Nome: Otávio Lima Moraes

## Sobre o problema

O exercício consiste em receber um vetor de números inteiros não negativos e organizar seus elementos de forma que, ao concatená-los, seja formado o maior número possível.

A resposta deve ser retornada como uma string, pois o resultado pode ser muito grande para ser armazenado em uma variável do tipo inteiro.

## Exemplo

**Entrada:**
```c
nums = [3, 30, 34, 5, 9]
```

**Saída:**
```text
"9534330"
```

Nesse exemplo, os números são reorganizados para formar a maior sequência possível: 9, 5, 34, 3 e 30.

## Minhas dificuldades

Minha maior dificuldade nesse exercício foi entender como funcionaria a ordenação dos números, pois não seria possível simplesmente organizá-los em ordem crescente ou decrescente. Foi necessário entender como comparar as concatenações de dois números para descobrir qual ordem produziria o maior resultado.

Outra dificuldade foi compreender como realizar a conversão de números inteiros para strings e como juntar esses valores para construir a resposta final.

Também tive dificuldade inicialmente em entender onde o `qsort` entraria na solução e como ele utilizaria uma função de comparação própria para organizar o vetor de acordo com a lógica necessária para resolver o problema.
