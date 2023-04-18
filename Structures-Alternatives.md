# 1. Opérateurs Relationnels
Se sont aussi des **opérateurs de comparaisons**.

Ces opérateurs peuvent s’appliquer sur les `nombres`, les `chaînes de caractères` et les `booléens`.

Ces opérateurs renvoient une valeur **booléenne** (True ou False).

* **Strictement Inférieur** `<` :

Exemple :

```Python
a=23 < 55
print(a)
```
Output :
```Python
True
```
* **Strictement Supérieur** `>` :

Exemple :
```Python
B=7>12
print(B)
```
output :
```Python
False
```
* **Inférieur ou égal** `<=` :

Exemple :
```Python
print(3<=3)
```
Output :
```Python
True
```
* **Supérieur ou égal** >= :

Exemple :
```Python
print(4>=7)
```
Output :
```Python
False
```
* **Egal** `==` :

Exemple :
```Python
print('p'=='p')
```
Output :
```Python
True
```
* **Différent** `!=` :

Exemple :
```Python
print(3!=3.0)
```
Output :
```Python
True
```
Résumé :
|Symbole|Opération|Exemple|
|:---:| :---: | :---: |
|<|Strictement Inférieur|4 < 8|
|>|Strictement Supérieur|4 > 8|
|<=|Inférieur ou égal|1 <= 0.1|
|>=|Supérieur ou égal|8 >= 8|
|==|Egal|5 == 7|
|!=|Différent|6 ! = 1|
***
# 2. Opérateurs Logiques
Ces opérateurs ne peuvent s’appliquer que sur les **booléens**.

Ces opérateurs renvoient une valeur **booléenne** (True ou False).

* **Disjonction** `or` :

Exemple :

```Python
a=1==2
b=5>2
print(a or b)
```
Output :
```Python
True
```
* **Conjonction** `and` :

Exemple :
```Python
print(3>6 and 1==1)
```
Output :
```Python
False
```
* **Négation** `not` :

Exemple :
```Python
print(not 1>6)
```
Output :
```Python
True
```
Résumé :
|Symbole|Opération|Exemple|
|:---:| :---: | :---: |
|or|Disjonction|A or B|
|and|Conjonction|A and B|

**Table de vérité de `or`** :
|A|B|A or B|
|:---:| :---: | :---: |
|True|True|True|
|True|False|True|
|False|True|True|
|False|False|False|

**Table de vérité de `and`** :
|A|B|A and B|
|:---:| :---: | :---: |
|True|True|True|
|True|False|False|
|False|True|False|
|False|False|False|

**Table de vérité de `not`** :
|A|not A|
|:---:| :---: |
|True|False|
|False|True|
