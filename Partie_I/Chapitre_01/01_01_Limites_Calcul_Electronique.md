# 1.1 — Les limites du calcul électronique

## Le paradigme électronique dominant

Toute l'informatique moderne repose sur un principe fondamental : **le calcul par séquence d'instructions**.

Un processeur exécute une instruction après l'autre, dans un ordre déterminé par un programme. Même les architectures parallèles (multi-cœurs, GPU) restent fondamentalement séquentielles : elles exécutent plusieurs séquences en parallèle, mais chaque séquence reste linéaire.

## Les contraintes physiques de l'électronique

### Vitesse limitée

Les électrons dans un matériau conducteur se déplacent à des vitesses bien inférieures à la vitesse de la lumière :
- **Vitesse de dérive** : ~10⁶ m/s (dans le cuivre)
- **Vitesse de propagation** : ~10⁸ m/s (vitesse des ondes électromagnétiques)
- **Fréquence d'horloge** : limitée à quelques GHz par les délais de propagation

### Consommation énergétique

Chaque opération électronique consomme de l'énergie pour :
- **Charger/décharger** les capacités parasites
- **Faire circuler** les courants dans les résistances
- **Commutations** des transistors

Résultat : des puissances de plusieurs centaines de watts pour les GPU modernes.

### Chaleur et dissipation

L'énergie consommée se transforme en chaleur :
- **Densité de puissance** : jusqu'à 500 W/cm² dans les puces modernes
- **Limite de refroidissement** : contrainte majeure pour l'augmentation des performances
- **Effet Joule** : pertes par résistance électrique

### Limites de parallélisation

Même avec des milliers de cœurs :
- **Communication** entre cœurs reste limitée par la bande passante
- **Synchronisation** nécessite des horloges globales
- **Cohérence mémoire** devient un goulot d'étranglement

## Le mur technologique

### Loi de Moore en fin de course

La miniaturisation des transistors atteint ses limites physiques :
- **Taille atomique** : quelques nanomètres seulement
- **Effets quantiques** : fuites de courant, instabilité
- **Coûts de fabrication** : exponentiels

### Le mur de la puissance

Même si on pouvait continuer à miniaturiser :
- **Densité de puissance** deviendrait intenable
- **Refroidissement** impossible
- **Fiabilité** en chute libre

### Le mur de la latence

Les délais de propagation deviennent comparables aux temps de calcul :
- **Latence mémoire** : plusieurs centaines de cycles
- **Latence réseau** : millisecondes pour les systèmes distribués
- **Bottleneck** : la communication devient plus lente que le calcul

## Pourquoi chercher une alternative ?

Les limitations de l'électronique ne sont pas seulement techniques : elles sont **fondamentales**.

L'électronique est intrinsèquement :
- **Séquentielle** : nécessite un ordre d'exécution
- **Temporelle** : dépend du temps (horloge)
- **Énergivore** : consomme beaucoup d'énergie
- **Lente** : limitée par la vitesse de propagation électrique

Pour une intelligence artificielle qui doit :
- **Traiter en temps réel** des flux massifs de données
- **Fonctionner avec très peu d'énergie** (edge computing)
- **Réagir instantanément** (robotique, véhicules autonomes)
- **Calculer en parallèle** des opérations complexes

Il faut un nouveau substrat physique.

## La lumière comme alternative

La lumière offre des propriétés radicalement différentes :
- **Vitesse maximale** : c (vitesse de la lumière)
- **Pas de masse** : pas d'inertie, pas de résistance
- **Parallélisme naturel** : plusieurs longueurs d'onde simultanées
- **Faible consommation** : propagation passive
- **Pas d'horloge** : calcul instantané par propagation

Dans les sections suivantes, nous explorerons comment ces propriétés peuvent être exploitées pour créer un nouveau type de calcul : **le calcul structurel par la lumière**.

