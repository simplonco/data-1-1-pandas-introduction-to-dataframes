---
title: "1.1 Pandas - Introduction to DataFrames"
description: "Découvre Pandas, la bibliothèque de référence pour manipuler des données en Python, et apprends à créer et modifier tes premiers DataFrames."
show_toc: true
---

## Introduction

C'est parti pour traiter de la data avec Python. Après tous les exercices d'algorithmie, tu es maintenant prêt. Tu vas pouvoir utiliser tes connaissances en Python pour du concret.

Tu te demandes certainement "Pourquoi une nouvelle bibliothèque?" Mais ce n'est pas juste une bibliothèque, car celle-ci vous permet de travailler avec "Panel data." : AKA Pandas! Ce sera ta bibliothèque principale pour le retraitement de données dans les semaines à venir.

![](images/pandas.jpg)

## Objectifs

- ✅ Découvrir la bibliothèque Pandas
- ✅ Créer des tableaux 'DataFrame' avec Pandas
- ✅ Manipuler des DataFrame

## Connaissances théoriques

### Des datas et des tableaux

Pandas sert à manipuler des tableaux que nous appellerons `DataFrame`.  
Un **dataframe** est un **tableau de données**. Les données sont rangées par colonne et ligne, exactement comme dans une feuille Excel ou une base de données SQL. Par exemple en Python, une colonne d'un dataframe, appelée **Series**, peut être considérée comme une liste, ce qui donne accès à tous les mécanismes que vous connaissez sur les listes.

![](images/series-et-dataframe.png)

**La configuration sous forme de dataframe est très pratique pour l'analyse de données**. Elle a donc été adoptée par les Data Analysts.

Pandas permet d'effectuer de l'algèbre relationnelle, notamment des jointures (comme dans SQL). Nous y reviendrons dans d'autres ressources plus avancées.

![](images/algebre-relationnelle.jpg)

### Et Pandas dans tout ça ?

![](images/pandas-et-numpy.png)

Techniquement, **Pandas s'appuie sur la bibliothèque NumPy**, que tu connais déjà. Pandas limite les dimensions à 2 (lignes x colonnes), et ajoute un grand nombre d'attributs (en-têtes de colonnes et de lignes, etc...) et de méthodes, qui seront très adaptés au traitement de données.

### Création de DataFrames

Nous allons commencer dans cette ressource par créer des DataFrames manuellement. Plus tard, nous verrons comment importer des données depuis des fichiers ou des bases de données, mais chaque chose en son temps.

```python
import pandas as pd
pd.DataFrame([1,2,42])
```

![](images/dataframe-depuis-liste.png)

Ici je crée un DataFrame à partir d'une liste. Tu peux créer un DataFrame à partir de toutes les structures de données que tu connais déjà (listes, dictionnaires, arrays NumPy).

Par défaut, les en-têtes de ligne et les en-têtes de colonnes sont numérotés à partir de 0. Pour changer les noms de colonnes, par des libellés plus explicites, tu peux utiliser le paramètre `columns` :

```python
pd.DataFrame([1,2,42], columns=["number"])
```

![](images/dataframe-avec-columns.png)

Dans un notebook (Google Colab, Jupyter), le DataFrame écrit sur la dernière ligne d'une cellule s'affiche sous forme de tableau, comme dans les captures ci-dessus. Dans un script Python, utilise `print(...)` pour l'afficher.

**Documentation officielle de la fonction DataFrame de Pandas, avec exemples**

[https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.html](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.html)
{:.alert-info}

## Ressources

Pour résoudre cette ressource, tu auras besoin des ressources suivantes. Ouvre le challenge, lis les consignes, puis lis ces ressources en fonction des questions demandées.

**Création d'un DataFrame à partir d'une liste**

[https://pythonexamples.org/pandas-create-dataframe-from-list-of-lists/](https://pythonexamples.org/pandas-create-dataframe-from-list-of-lists/)
{:.alert-info}

**Création d'un DataFrame à partir d'un dictionnaire**

[https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.from_dict.html](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.from_dict.html)
{:.alert-info}

**Suppression d'une ligne ou une colonne d'un DataFrame**

[https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.drop.html](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.drop.html)
{:.alert-info}

## Challenge

<!-- Image inaccessible lors de la conversion : https://pics.me.me/this-is-how-qdbzhistor-pandas-came-to-exist-dbz-fusion-14451920.png -->

Pour réaliser ce challenge, crée toi une copie du notebook ci-après et réalise toutes les missions : [1.1 Pandas - Introduction to DataFrames](https://colab.research.google.com/github/simplonco/data-1-1-pandas-introduction-to-dataframes/blob/main/challenge.ipynb)

Tu trouveras aussi tous les exercices du notebook ci-dessous. Les consignes sont en anglais.

```python
import pandas as pd
```

### Mission 1

![](images/mission-1-fruit.png)

Create a "fruit" dataframe that reflects the above example **using a list** data structure.

[This resource could help you](https://datatofish.com/list-to-dataframe/).

### Mission 2

Create a "fruit_vendors" dataframe that reflects the below example **using a dictionary** data structure.

![](images/mission-2-fruit-vendors.png)

[This resource could help you.](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.from_dict.html)

### Mission 3

Use a loop to display the values from each column in the dataframe from mission 2.

[This resource could help you](https://www.w3schools.com/python/pandas/ref_df_items.asp)

### Mission 4

Delete the first row of the dataframe from mission 2.

[This resource could help you.](https://sparkbyexamples.com/pandas/pandas-drop-first-row-of-dataframe/)

### Mission 5

Delete the first column from the dataframe from mission 2.

### Critères de réussite

* Toutes les missions ont été réalisées

---

[Voir la solution](solution){:.alert-info}
