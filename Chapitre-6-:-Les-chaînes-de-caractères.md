# 1. Notion de chaînes de caractères
Une **chaîne de caractères** est une structure de donnée en particulier, c’est une séquence de caractères qui est utilisée pour représenter du texte.

Exemple :
```Python
information = "Python est un langage de programmation de haut niveau"
```
# 2. Création de chaîne de caractères
Pour créer une chaîne de caractères, on peut assigner une série de caractères à une variable en utilisant des guillemets simples `'...'` ou des guillemets doubles `"..."`.

Exemple :
```Python
Remarque1 = 'Python est un langage de programmation'

Remarque2 = "Python est un langage de programmation"
```
# 3. Parcours d’une chaîne de caractères
## 3.1. Principe d’indexage
Comme les listes, les chaînes de caractères sont **indexées** par indices positifs et aussi négatifs.

Exemple :
```Python
Hello  = "Bonjour Python!"
```
Le premier `n` est d'indice 2 et dernier d’indice -1.
## 3.2. Accès aux éléments d’une chaîne de caractères
On peut accéder à un élément (caractère) en se basant sur son indice.

Syntaxe :
```Python
chaine[indice]
```
Exemple :
```Python
Hello = "Bonjour Python!"

# Accéder au caractère 'j'
print(Hello[3])
```
Output :
```Python
j
```
Remarque :

Les chaînes de caractères sont des structures de donnes **immutables** cad on ne peut pas les modifier après leur création.

Exemple :
```Python
Hello  = "Bonjour Python!"

Hello[0] = 'A'
```
Output :
```Python
TypeError: 'str' object does not support item assignment
```
## 3.3. Parcours d’une chaîne de caractères par indice
Exemple :
```python
Hello = "Bonjour Python!"

# On remarque que cette chaîne est de longueur : 15

for i in range(15):
    print(Hello[i])
```
Output:
```Python
B
o
n
j
o
u
r

P
y
t
h
o
n
!
```
## 3.4. Parcours d’une chaîne de caractères par élément
Exemple :
```Python
Hello = "Bonjour Python!"

# On remarque que cette chaîne est de longueur : 15

for x in Hello :
    print(x)
```
Output:
```Python
B
o
n
j
o
u
r

P
y
t
h
o
n
!
```
# 4. Concaténation de chaînes de caractères

Syntaxe :
```Python
nouvelle_chaine = chaine1 + chaine2
```
Exemple :
```Python
Hel = "Bonjour"
lo = "Python"
Hello = Hel + lo
print(Hello)
```
output :
```
BonjourPython
```
# 5. Duplication d’une chaîne de caractère

Exemple :
```Python
Hello = 'Hello'
Hello3 = Hello*3
print(Hello3)
```
Output :
```Python
HelloHelloHello
```
# 6. Longueur d’une chaîne de caractère
La longueur d’une chaîne de caractères est son nombre d’éléments.

La fonction len() renvoie la longueur de la chaîne de caractères qu’on lui passe en paramètre.

Syntaxe :
```Python
len(chaine)
```
Exemple :
```Python
Hello = 'Bonjour'

print(len(Hello))
```
Output :
```Python
7
```
