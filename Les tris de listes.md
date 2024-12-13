# Examen 1 : Tri à Bulles (Bubble Sort)

Durée : 1 heure

Langage : Python 3.x

Sujet : Le tri à bulles est un algorithme de tri simple mais peu performant, consistant à parcourir un tableau et échanger les éléments adjacents s’ils ne sont pas dans le bon ordre, jusqu’à ce que la liste soit triée.

Tâches :

1. Implémenter une fonction bubble_sort(lst) qui prend en entrée une liste de nombres et la trie en place du plus petit au plus grand à l’aide du tri à bulles.
    - Vous veillerez à ce que l’implémentation suive la méthode standard du bubble sort : comparer chaque pair d’éléments adjacents et échanger si nécessaire, en répétant le processus jusqu’à ce qu’aucun échange ne soit effectué au cours d’un parcours complet de la liste.
2. Tester votre fonction sur au moins trois cas :
   - Une liste déjà triée.
   - Une liste triée à l’envers.
   - Une liste de nombres aléatoires (au moins 10 éléments).

    Afficher la liste avant et après le tri.
3. Pour aller plus loin :
Modifier votre code pour qu’il s’arrête plus tôt si, après un passage complet, aucun échange n’a été effectué (amélioration du bubble sort).



# Examen 2 : Tri Rapide (Quick Sort)

Durée : 1 heure
Langage : Python 3.x

Sujet : Le tri rapide (quick sort) est un algorithme de tri très répandu, basé sur le partitionnement d’un tableau autour d’un pivot puis le tri récursif des sous-listes.

Tâches :
1. Implémenter une fonction quick_sort(lst) qui retourne une nouvelle liste triée (ou trie en place, au choix).
      - Vous devez choisir une stratégie pour sélectionner le pivot (par exemple : premier élément, dernier élément, élément médian, pivot aléatoire).
      - Implémenter la phase de partitionnement et la récursion.
2. Tester votre fonction sur :
      - Une liste de nombres aléatoires (une vingtaine d’éléments).
      - Une liste de chaînes de caractères, par exemple [“banana”, “apple”, “cherry”].
      - Vérifier que le résultat est bien trié dans l’ordre alphabétique pour les chaînes et croissant pour les nombres.
3. Optionnel :
   - Ajouter une condition pour basculer vers un tri par insertion lorsque les sous-listes deviennent très petites (optimisation courante du quick sort).



# Examen 3 : Tri par Insertion (Insertion Sort)

Durée : 1 heure
Langage : Python 3.x

Sujet : Le tri par insertion (insertion sort) insère les éléments d’un tableau dans une liste triée croissante au fur et à mesure.

Tâches :
1. Implémenter une fonction insertion_sort(lst) qui prend une liste et la trie du plus petit au plus grand avec le tri par insertion.
    - L’idée est de considérer que la partie à gauche de l’index courant est déjà triée, et d’y insérer la valeur courante à la bonne position.
2. Tester votre fonction sur :
    - Une liste déjà presque triée (ex : [1,2,3,5,4]) pour voir si l’algorithme la trie rapidement.
    - Une liste de nombres aléatoires.
    - Une liste contenant des valeurs dupliquées (ex : [3,1,2,2,5,2]).
3. Pour aller plus loin :
   - Implémenter une version de l’insertion sort utilisant une recherche dichotomique pour trouver la position d’insertion, afin d’améliorer légèrement les performances sur la partie insertion.



# Examen 4 : Tri par Fusion (Merge Sort)

Durée : 1 heure
Langage : Python 3.x

Sujet : Le tri par fusion (merge sort) est un algorithme basé sur une stratégie diviser pour régner. Il divise la liste en deux moitiés, trie chaque moitié récursivement, puis fusionne les deux listes triées.

Tâches :
1. Implémenter une fonction merge_sort(lst) qui :
     - Divise la liste en deux moitiés jusqu’à obtenir des listes unitaires ou vides.
     - Fusionne les listes triées en une liste finale triée.
Pour la fusion, vous pouvez écrire une fonction auxiliaire fusionner(left, right) qui prend deux listes triées et retourne une liste triée combinant leurs éléments.
2. Tester votre fonction sur :
     - Une liste de nombres mélangés.
     - Une liste très courte (1 ou 2 éléments).
     - Une liste comportant des doublons.
4. Pour aller plus loin :
     - Ajouter un critère pour basculer vers l’insertion sort pour les listes de petite taille, une optimisation courante (similaire au quick sort).
