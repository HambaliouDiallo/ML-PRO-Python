Durée : 1 heure
Langage : Python 3.x

Sujet : Les générateurs en Python permettent de créer des itérateurs en écrivant des fonctions utilisant le mot-clé `yield`. Ils offrent un moyen efficace de produire des séquences sans charger toute la liste en mémoire.

Tâches :

1. Générateur de suite simple
      - Écrire une fonction générateur compter(start, end) qui produit tous les entiers de start à end inclus.
      - Tester en itérant dessus et en affichant les valeurs produites.
2. Générateur filtrant
      - Écrire un générateur nombres_pairs(iterable) qui prend un itérable de nombres et ne yield que les nombres pairs.
      - Tester ce générateur avec une liste de nombres de 1 à 10 et afficher uniquement les pairs.
3. Générateur infini avec pause
      - Écrire un générateur fibonacci() qui produit la suite de Fibonacci sans fin (0, 1, 1, 2, 3, 5, 8, …).
      - Dans le code principal, afficher les 10 premiers termes puis arrêter l’itération.
      - Astuce : vous pouvez utiliser un for avec break ou itertools.islice.
4. Générateur de puissances
      - Écrire une fonction générateur_puissance(n) qui prend un entier n et produit les puissances de 2 jusqu’à n.
      - Tester ce générateur avec n=10 et afficher les valeurs produites.