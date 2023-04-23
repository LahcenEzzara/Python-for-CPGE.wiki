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
|Elément|'Youssef'|'Khadija'|'Soukaina'|'Ahmed'|
|:---:| :---: | :---: | :---: | :---: |
|Indice Positif|0|1|2|3|
|Indice Négatif|-4|-3|-2|-1|

L’élément `'Khadija'` est d’indice `1`, alors pour accéder à cet élément on écrit `L[1]`, et `-3` est aussi son indice alors on peut accéder au même élément `'Khadija'` avec `L[-3]`.

```Python
# Affichage de 'Khadija' :

L = ['Youssef', 'Khadija', 'Soukaina', 'Ahmed']

print(L[1])

# ou bien :

print(L[-3])
```
Output :
```Python
Khadija
Khadija
```
Remarques :
* L’un des avantages des indices négatifs est la possibilité d’accéder au dernier élément de la liste sans connaitre sa longueur ( L[-1] ).
* Les listes sont des structures de données mutables cad on peut les modifier après leur création.
Exemple :
```Python
L = ['Youssef', 'Khadija', 'Soukaina', 'Ahmed']

print("L avant modification :", L)

L[0] = 'Mohamed'

print("L après modification :", L)
```
Output :
```Python
L avant modification : ['Youssef', 'Khadija', 'Soukaina', 'Ahmed']
L après modification : ['Mohamed', 'Khadija', 'Soukaina', 'Ahmed']
```
On remarque que le premier élément de la liste L `'Youssef'` a été remplacé par `'Mohamed'`.
***
## 3.2. Parcours d’une liste par Indice
```Python
L = ['Youssef', 'Khadija', 'Soukaina', 'Ahmed']
```
Dans ce cas on connait que la longueur de la liste L est : 4
```Python
L = ['Youssef', 'Khadija', 'Soukaina', 'Ahmed']

for i in range(4) :
    print(L[i])
```
Output :
```Python
Youssef
Khadija 
Soukaina
Ahmed
```
A chaque fois i prend une valeur de 0 à 3 alors on affiche L[i] l’élément d’indice i.
***
## 3.3. Parcours d’une liste par Élément
```Python
L = ['Youssef', 'Khadija', 'Soukaina', 'Ahmed']

for x in L :
    print(x)
```
Dans ce cas x prend les valeurs des éléments de L au lieu des valeurs des indices.
