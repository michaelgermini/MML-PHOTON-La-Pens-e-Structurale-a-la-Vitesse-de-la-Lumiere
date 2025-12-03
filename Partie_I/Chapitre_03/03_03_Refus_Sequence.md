# 3.3 — Le refus de la séquence

## Introduction

Le calcul numérique traditionnel repose sur le dogme : exécuter une instruction après l'autre. Le calcul structurel inverse ce principe : tout ce qui peut être fait en parallèle doit être fait en parallèle, tout ce qui peut être propagé doit être propagé plutôt que séquencé.

## Le dogme séquentiel

### Principe fondamental

Dans un système séquentiel :
- Instruction 1 → exécution → résultat 1
- Instruction 2 → exécution → résultat 2
- Instruction 3 → exécution → résultat 3

Chaque instruction **attend** la précédente.

### Origines historiques

**Machine de Babbage (1837) :**
- Première machine séquentielle
- Instructions sur cartes perforées
- Exécution une par une

**Architecture de von Neumann (1945) :**
- Programme en mémoire
- Instructions séquentielles
- Modèle dominant depuis

### Limitations

Le séquentiel impose :
- **Latence cumulée** : temps total = somme des temps
- **Goulots d'étranglement** : opérations lentes bloquent tout
- **Complexité** : synchronisation nécessaire
- **Énergie** : chaque étape consomme

## Le parallélisme partiel

### Tentatives d'amélioration

**Multi-cœurs :**
- Plusieurs séquences en parallèle
- Mais chaque séquence reste séquentielle
- Synchronisation complexe

**GPU :**
- Milliers de cœurs
- Mais toujours des séquences
- Goulots d'étranglement mémoire

**Pipelines :**
- Plusieurs instructions simultanées
- Mais ordre strict nécessaire
- Hazards de données

### Limites fondamentales

Même avec parallélisation :
- **Séquentialité reste** : dans chaque thread
- **Synchronisation nécessaire** : entre threads
- **Goulots d'étranglement** : mémoire, communication

## Le parallélisme total

### Principe structurel

Dans un système structurel :
- **Toutes les opérations** définies simultanément
- **Toutes les opérations** exécutées en parallèle
- **Pas d'ordre** nécessaire
- **Pas de synchronisation** nécessaire

### Exemple MML

```mml
[[A B C]]
   -> {Mesh}
   [[D E F]]
```

Toutes les opérations :
- A → D, A → E, A → F
- B → D, B → E, B → F
- C → D, C → E, C → F

Se font **simultanément** par propagation.

### Avantage

- **Latence minimale** : temps de propagation uniquement
- **Pas de goulot d'étranglement** : tous les chemins indépendants
- **Pas de synchronisation** : propagation naturelle
- **Efficacité maximale** : parallélisme total

## Propagation vs séquence

### Propagation

**Caractéristiques :**
- Tous les chemins simultanés
- Pas d'ordre nécessaire
- Structure détermine résultat
- Temps = longueur de chemin

**Exemple optique :**
```
A ──▶ Guide ──▶ B
```

Propagation instantanée (à la vitesse de la lumière).

### Séquentialité

**Caractéristiques :**
- Chemins un par un
- Ordre strict nécessaire
- Programme détermine résultat
- Temps = somme des temps

**Exemple électronique :**
```
A → CPU → B → CPU → C
```

Chaque étape attend la précédente.

## Dimensions parallèles

### Spatial

Plusieurs lanes simultanées :
```
Lane 1 ──▶ Opération 1
Lane 2 ──▶ Opération 2
Lane 3 ──▶ Opération 3
```

Toutes en parallèle.

### Spectrale

Plusieurs longueurs d'onde simultanées :
```
λ₁ ──▶ Opération 1
λ₂ ──▶ Opération 2
λ₃ ──▶ Opération 3
```

Toutes dans le même guide.

### Temporelle

Plusieurs modulations simultanées :
```
RF₁ ──▶ Opération 1
RF₂ ──▶ Opération 2
RF₃ ──▶ Opération 3
```

Toutes sur la même onde.

### Combinée

Toutes les dimensions simultanées :
```
Lane_i × λ_j × RF_k ──▶ Opération[i,j,k]
```

Parallélisme massif multidimensionnel.

## Avantages du refus de séquence

### Vitesse

- **Latence minimale** : propagation uniquement
- **Pas d'attente** : toutes les opérations simultanées
- **Vitesse maximale** : limitée seulement par c

### Efficacité

- **Pas d'énergie de synchronisation** : propagation passive
- **Pas de goulot d'étranglement** : tous les chemins indépendants
- **Utilisation maximale** : toutes les ressources simultanées

### Simplicité

- **Pas de programme** : structure = fonction
- **Pas de synchronisation** : propagation naturelle
- **Pas de gestion d'état** : propagation continue

## Défis du parallélisme total

### Conception

- **Trouver la bonne structure** : pas évident
- **Optimiser la topologie** : minimiser pertes, croisements
- **Gérer la complexité** : structures peuvent être complexes

### Fabrication

- **Précision nécessaire** : structures doivent être exactes
- **Tolérances strictes** : phases, longueurs critiques
- **Coûts** : fabrication peut être coûteuse

### Reconfiguration

- **Structure fixe** : une fois fabriquée
- **Reconfiguration lente** : millisecondes
- **Flexibilité limitée** : matrices pré-programmées

## Solutions hybrides

### Optique + Électronique

- **Calcul linéaire** : optique (rapide, efficace)
- **Non-linéarités** : électronique (flexible)
- **Mémoire** : électronique (abondante)
- **Contrôle** : électronique (rapide)

### Avantages

- **Meilleur des deux mondes** : vitesse optique + flexibilité électronique
- **Efficacité** : chaque technologie où elle excelle
- **Pragmatique** : réaliste avec technologies actuelles

## Synthèse

Le refus de la séquence représente :
1. **Un nouveau paradigme** : parallélisme total
2. **Une efficacité maximale** : pas d'attente
3. **Une simplicité** : pas de synchronisation
4. **Un défi** : conception et fabrication

La photonique permet ce refus naturellement par propagation simultanée.

Dans la section suivante, nous explorerons comment propagation = exécution.

