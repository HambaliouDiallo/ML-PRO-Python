Durée : 1 heure
Langage : Python (version 3.x)

Sujet de l’examen : Vous êtes chargé de résoudre un problème d’optimisation simplifié inspiré du Voyageur de Commerce (TSP). On vous fournit une liste de villes sous forme de nœuds avec leurs coordonnées (x,y), et vous devez :


## 1.	Charger et représenter les données
On vous donne un fichier texte villes.txt contenant sur chaque ligne :

```
NomVille X Y
```

Par exemple :

```
Paris 48.8567 2.3522
Bordeaux 44.84 -0.58
Marseille 43.2964 5.37
...
```

Tâches :
-	Écrire une fonction charger_villes(chemin) qui prend en paramètre le chemin du fichier (ex : “villes.txt”) et retourne une liste de tuples (NomVille, X, Y).
-	Afficher la liste des villes chargées ainsi que leur nombre total.


## 2.	Calcul des distances
Vous allez implémenter un calcul de distance Euclidienne entre deux villes.

Tâches :
- Écrire une fonction distance(villeA, villeB) qui, étant donné deux tuples (NomVille, X, Y), retourne la distance Euclidienne entre elles.
- Tester votre fonction en affichant la distance entre au moins 2 paires de villes de votre liste.

## 3.	Heuristique simple pour le Voyageur de Commerce
Le but ici n’est pas de résoudre parfaitement le TSP, mais de proposer une heuristique simple :
Partir de la première ville de la liste, puis à chaque étape, aller à la ville la plus proche non encore visitée. Continuer jusqu’à avoir visité toutes les villes.

Tâches :
- Écrire une fonction itineraire_greedy(villes) qui, donnée la liste de villes, retourne une liste représentant l’ordre des visites de ces villes selon l’heuristique décrite (une liste de tuples ou de noms de villes).
- Afficher l’ordre proposé par l’algorithme.

## 4.	Calcul de la distance totale de la tournée
Une fois que vous avez l’itinéraire, vous devez calculer la distance totale parcourue.

Tâches :
- Écrire une fonction distance_totale(itineraire) qui calcule la somme des distances entre chaque ville dans l’ordre donné par l’itinéraire, en considérant que l’on ne revient pas à la ville de départ.
- Afficher la distance totale de la tournée retournée par votre heuristique.
    
## 5.	Affichage et analyse
Pour terminer :
- Afficher un récapitulatif : nombre total de villes, itinéraire trouvé, distance totale.
- Discuter brièvement (en commentaire dans le code) des limites de cette approche heuristique. Par exemple : pourquoi n’est-elle pas optimale ? Quels sont les problèmes éventuels de cette méthode sur un plus grand ensemble de villes ?
