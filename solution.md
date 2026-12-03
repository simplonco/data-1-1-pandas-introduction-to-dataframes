---
title: "1.1 Pandas - Introduction to DataFrames - Solution"
description: "Découvre Pandas, la bibliothèque de référence pour manipuler des données en Python, et apprends à créer et modifier tes premiers DataFrames."
show_toc: true
parent: "1.1 Pandas - Introduction to DataFrames"
---

Voici une solution pour chaque mission du [notebook du challenge](https://colab.research.google.com/github/simplonco/data-1-1-pandas-introduction-to-dataframes/blob/main/challenge.ipynb). Ce n'est pas la seule possible, mais elle fonctionne !

Dans un notebook, il suffit d'écrire le nom du DataFrame sur la dernière ligne d'une cellule pour l'afficher. Ici, on utilise `print(...)` pour que le code fonctionne aussi dans un script Python.

```python
import pandas as pd
```

## Mission 1

> Create a "fruit" dataframe that reflects the above example **using a list** data structure.

```python
fruit = pd.DataFrame([[30, 21]], columns=['Apples', 'Bananas'])
print(fruit)
#    Apples  Bananas
# 0      30       21
```

La liste contient **une liste par ligne** : `[[30, 21]]` donne une seule ligne avec deux valeurs. Avec `[30, 21]` (une seule paire de crochets), on obtiendrait au contraire deux lignes et une seule colonne.

## Mission 2

> Create a "fruit_vendors" dataframe that reflects the below example **using a dictionary** data structure.

```python
fruit_vendors = pd.DataFrame({
    'Apples': {'2017 Sales': 35, '2018 Sales': 41},
    'Bananas': {'2017 Sales': 21, '2018 Sales': 34},
})
print(fruit_vendors)
#             Apples  Bananas
# 2017 Sales      35       21
# 2018 Sales      41       34
```

Les clés du dictionnaire deviennent les **noms de colonnes**. Chaque valeur est elle-même un dictionnaire dont les clés deviennent les **en-têtes de ligne** (l'index).

Autre écriture possible, avec des listes et le paramètre `index` :

```python
fruit_vendors = pd.DataFrame(
    {'Apples': [35, 41], 'Bananas': [21, 34]},
    index=['2017 Sales', '2018 Sales'],
)
print(fruit_vendors)
#             Apples  Bananas
# 2017 Sales      35       21
# 2018 Sales      41       34
```

## Mission 3

> Use a loop to display the values from each column in the dataframe from mission 2.

```python
for column in fruit_vendors.columns:
    print(column, fruit_vendors[column].values)
# Apples [35 41]
# Bananas [21 34]
```

Il y a beaucoup d'autres façons de faire, par exemple avec la méthode `.items()`, qui renvoie le nom de chaque colonne et la Series correspondante :

```python
for column, values in fruit_vendors.items():
    print(column, values.tolist())
# Apples [35, 41]
# Bananas [21, 34]
```

## Mission 4

> Delete the first row of the dataframe from mission 2.

```python
# Avec le nom de la ligne, si on le connaît
print(fruit_vendors.drop('2017 Sales'))
#             Apples  Bananas
# 2018 Sales      41       34

# Avec sa position : « supprimer la première ligne »
print(fruit_vendors.drop(fruit_vendors.index[0]))
#             Apples  Bananas
# 2018 Sales      41       34
```

Attention : `drop` ne modifie pas le DataFrame d'origine, il renvoie un nouveau DataFrame.

```python
print(fruit_vendors)
#             Apples  Bananas
# 2017 Sales      35       21
# 2018 Sales      41       34
```

Pour garder la modification, il faut réaffecter le résultat (`fruit_vendors = fruit_vendors.drop(...)`) ou utiliser `inplace=True`. On ne le fait pas ici, pour que la mission 5 parte du DataFrame complet.

## Mission 5

> Delete the first column from the dataframe from mission 2.

```python
# Avec le nom de la colonne, si on le connaît
print(fruit_vendors.drop(columns='Apples'))
#             Bananas
# 2017 Sales       21
# 2018 Sales       34

# Avec sa position : « supprimer la première colonne »
print(fruit_vendors.drop(columns=fruit_vendors.columns[0]))
#             Bananas
# 2017 Sales       21
# 2018 Sales       34
```

Le paramètre `columns` indique à `drop` qu'on supprime une colonne et non une ligne. On peut aussi écrire `fruit_vendors.drop('Apples', axis=1)`.
