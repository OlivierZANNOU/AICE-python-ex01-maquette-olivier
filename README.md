# AICE-python-ex01-maquette-olivier
Pour présenter les nouveaux bâtiments de l'INSPEI, une équipe prépare une maquette faite de cubes identiques. Le plan du terrain est une grille appelée board. Chaque case indique le nombre de cubes empilés à cet endroit; une valeur de zéro signifie qu'il n'y a pas de bâtiment. La maquette doit être recouverte d'un film protecteur. Il faut donc calculer le nombre de faces visibles depuis l'extérieur. Les faces collées contre un bâtiment voisin ne sont pas visibles
### Objectif du projet
Écrire une fonction Python solution(board) pour calculer le nombre de faces extérieures à recouvrir d'une maquette 3D.

### Règles de comptage
Compter le dessus, le dessous, les faces sur les bords et la différence de hauteur entre voisins.

### Exemple
Pour board = [[1, 2], [0, 1]], le résultat est 18.

