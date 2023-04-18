Une structure répétitive ou boucle permet de répéter une portion de code.

La Boucle while

Syntaxe :

while Condition :
    Bloc d’Instructions

Tant que la Condition est vraie le bloc d'instructions s’exécute.
La boucle se répète jusqu’à ce que la Condition soit fausse.

Exemple :
i=1
while i<=10 :
    print("5 x",i,"=",5*i)
    i=i+1

Output :
5 x 1 = 5
5 x 2 = 10
5 x 3 = 15
5 x 4 = 20
5 x 5 = 25
5 x 6 = 30
5 x 7 = 35
5 x 8 = 40
5 x 9 = 45
5 x 10 = 50

La Boucle for

Syntaxe :

for élément in séquence :
    Bloc d'Instructions

La séquence est parcourue élément par élément, par élément.
On utilise la boucle for lorsqu’on connaît le nombre d'itérations.

Exemple :
for i in range(1,11):
    print("5 x",i,"=",5*i)

Output :
5 x 1 = 5
5 x 2 = 10
5 x 3 = 15
5 x 4 = 20
5 x 5 = 25
5 x 6 = 30
5 x 7 = 35
5 x 8 = 40
5 x 9 = 45
5 x 10 = 50

La fonction range() permet de générer une séquence de nombre selon début, fin et pas :
range(début, fin, pas), le début est par défaut 0, pas est par défaut 1.

Les Instructions break, continue

L’Instruction break
L'instruction break permet de stopper l’exécution d’une boucle (while ou for), sous une certaine condition.

Exemple :
for i in range(1,100):
    print(i)
    if i==5:
        break
Output :
1
2
3
4
5

L’Instruction continue
L'instruction continue permet de sauter à l'itération suivante, sans exécuter la suite du bloc d'instructions de la boucle courante.

Exemple :
for i in range(6):
    if i==3 :
        continue
    print(i)

Output :
0
1
2
4
5

Boucles Conditionnées

Les boucles conditionnelles permettent de répéter un bloc d'instructions jusqu'à ce qu'une condition spécifique soit satisfaite.

Exemple :
i=1
while True :
    if i>10 :
        break
    print(i)
    i+=2

Output :
1
3
5
7
9

Boucles Imbriquées

Une boucle imbriquée est le fait d’avoir une boucle à l’intérieur d’une autre.

Exemple :
for i in range(1,11):
    print("Table de multiplication de",i,":")
    for j in range(1,11):
        print(i,"x",j,"=",i*j)

Output :
Les tables de Multiplications.

Remarques :
