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
# 7. Recherche d’éléments dans une chaîne de caractères
## 7.1. Recherche d’indice d’un caractère dans une chaîne de caractères
Syntaxe :
```Python
chaine.index(caractere)
```
Exemple :
```Python
Hello = 'Bonjour'

i=Hello.index('B')
print(i)
```
Output :
```Python
0
```
## 7.2. Recherche d’une chaîne dans une chaîne de caractères
La méthode `find()` retourne l'indice de la première occurrence d'une sous-chaîne dans une chaîne donnée et si la sous-chaîne n'est pas trouvée dans la chaîne, la méthode renvoie -1.

Syntaxe :
```Python
chaine.find(chaîne2)
```
Exemple 1 :
```Python
Hello = 'Bonjour'

print(Hello.find("jour"))
```
Output :
```Python
3
```
Exemple 2 :
```Python
Hello = 'Bonjour'

print(Hello.find("soir"))
```
Output :
```Python
-1
```
# 8. Nombre d’occurrences d’une sous-chaîne dans d’une chaîne de caractères
La méthode `count()` permet de retourner le nombre d’occurrences d’une sous-chaîne dans d’une chaîne de caractères.

Syntaxe :
```Python
nombre = chaine.count(sous_chaîne)
```
Exemple :
```Python
Hello = "Bonjour Python"
n = Hello.count("on")
print(n)
```
output :
```Python
2
```
# 9. Changement de casse de chaîne de caractèrere
## 9.1. Minuscule
La méthode `lower()` est permet de convertir une chaîne de caractères en minuscules en retournant une nouvelle chaîne de caractères qui est une copie de la chaîne d'origine, mais avec toutes les lettres en minuscules.

Syntaxe :
```Python
nouvelle_chaine = chaine.lower()
```
Exemple :
```Python
Hello = 'Bonjour PYTHON'
Hello_Min = Hello.lower()
print(Hello_Min)
```
Output :
```Python
bonjour python
```
## 9.2. Majuscule
La méthode `upper()` permet de convertir une chaîne de caractères en majuscule en retournant une nouvelle chaîne de caractères qui est une copie de la chaîne d'origine, mais avec toutes les lettres en majuscules.

Syntaxe :
```Python
nouvelle_chaine = chaine.upper()
```
Exemple :
```Python
Hello = 'Bonjour python'
Hello_Maj = Hello.upper()
print(Hello_Maj)
```
Output :
```Python
BONJOUR PYTHON
```
## 9.3. Capitalisation

La méthode `capitalize()` permet convertir la première lettre d'une chaîne de caractères en majuscule et toutes les autres lettres en minuscules en retournant une nouvelle chaîne de caractères qui est une copie de la chaîne d'origine mais avec les modifications citées.

Syntaxe :
```Python
nouvelle_chaine = chaine.capitalize()
```
Exemple :
```Python
Hello = 'bonJoUr PyThon'
newhello = Hello.capitalize()
print(newhello)
```
Output :
```Python
Bonjour python
```
