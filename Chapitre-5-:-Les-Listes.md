# 1. Notion de List
Les variables ne permettent de stocker qu'une seule donnée à la fois.

Alors afin de stocker plusieurs données en une même variable, on fait appel aux **structures de données**.

Une **liste** est une structure de données qui contient une **série de valeurs**.

En Python, une liste peut contenir des valeurs de types différents.

Exemple :
```Python
# Une liste Age qui contient l’âge de chacun des étudiants d'une classe

Age = [20, 19, 21, 20, 19, 20, 20, 20]
```
Remarque :

Le nombre d’élément d’une liste s’appelle la **longueur** de la liste.

Exemple :
```Python
Age = [20, 19, 21, 20, 19, 20, 20, 20]
# Age est une liste de longueur : 8.
```
***
# 2. Création d’une Liste
## 2.1. Syntaxe
En Python, la création d’une liste se fait simplement par insertion des différentes valeurs entre crochets en les séparées par virgules.

Syntaxe :
```Python
L = [val1, val2 , ..., ValN]
```
Exemples :
```Python
# Création d'une liste vide :
L=[]

# Création de liste d'entiers :
L=[3, 8, 5, 0]

# Création de liste de données de types différents
L=[5, 'Hello', 3.14, 'Python', True]
```
Pour **afficher** une liste on utilise l’instruction `print`.

Exemple :
```Python
L=[5, 'Hello', 3.14, 'Python', True]
print(L)
```
Output :
```Python
[5, 'Hello', 3.14, 'Python', True]
```
***
## 2.2. Les fonctions `range()` et `list()`
La combinaison des fonctions `list()` et `range()` donne une liste dont les éléments sont la séquence d’entiers définie par la fonction `range()`.

Exemple :
```Python
L=list(range(1,11))

print(L)
```
Output :
```Python
[1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
```
***
# 3. Parcours d’une Liste
## 3.1. Principe d’indexage

En Python, les éléments d’une liste sont indexés par des entiers (Positifs et Négatif).

Exemple :
```Python
L = ['Youssef', 'Khadija', 'Soukaina', 'Ahmed']
```