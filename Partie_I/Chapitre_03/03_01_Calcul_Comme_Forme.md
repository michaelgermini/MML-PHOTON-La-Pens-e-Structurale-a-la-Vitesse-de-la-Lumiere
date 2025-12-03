# 3.1 — Le calcul comme forme

## Introduction

Dans les architectures traditionnelles, un calcul est une suite d'instructions exécutées dans un temps déterminé sur une mémoire adressable. Cette vision est un héritage du XIXe siècle. Un CPU n'est qu'un automate de Charles Babbage miniaturisé.

Mais la nature ne calcule pas comme ça. Elle calcule par continuité, par structure, par propagation.

## Calcul séquentiel vs calcul structurel

### Calcul séquentiel (traditionnel)

**Caractéristiques :**
- Instructions exécutées une par une
- Ordre déterminé par le programme
- Temps nécessaire pour la progression
- État global à chaque instant

**Exemple :**
```python
x = a + b
y = x * c
z = y + d
```

Chaque ligne attend la précédente.

### Calcul structurel (naturel)

**Caractéristiques :**
- Toutes les opérations définies simultanément
- Ordre déterminé par la structure
- Pas de temps interne (seulement propagation)
- États distribués

**Exemple MML :**
```mml
[[a b]]
   -> {Add}
   [[x]]
      -> {Multiply}
      [[y]]
         -> {Add}
         [[z]]
```

Toute la structure est définie d'un coup.

## La nature calcule par forme

### Exemples naturels

**L'eau qui coule :**
- Trouve le chemin optimal (principe de moindre action)
- Résout des équations différentielles implicitement
- Pas d'instructions, seulement structure

**La lumière qui se propage :**
- Suit les géodésiques (chemin le plus court)
- Résout l'équation d'onde automatiquement
- Pas de calcul explicite

**Les organismes vivants :**
- Croissance par structure (ADN → protéines → forme)
- Pas de programme séquentiel
- Émergence de la fonction

### Principe de moindre action

En physique, les systèmes suivent le principe de moindre action :
```
S = ∫ L dt → minimum
```

Le système **trouve** le chemin optimal sans calcul explicite.

## Calcul analogique

### Principe

Un calcul analogique utilise :
- Des grandeurs continues (pas discrètes)
- Des opérations physiques (pas logiques)
- Des structures (pas séquences)

### Exemples historiques

**Règle à calcul :**
- Multiplication par longueur
- Pas de calcul explicite
- Structure détermine résultat

**Ordinateurs analogiques :**
- Résolvent des équations différentielles
- Par circuits électriques
- Structure = fonction

### Avantages

- **Vitesse** : instantané (pas de séquence)
- **Simplicité** : structure simple
- **Efficacité** : pas de calcul explicite

### Limitations

- **Précision** : limitée par bruit
- **Flexibilité** : structure fixe
- **Complexité** : difficile pour problèmes complexes

## Calcul structurel optique

### Principe

Un réseau optique réalise un calcul par :
- **Structure géométrique** : détermine la fonction
- **Propagation lumineuse** : exécute le calcul
- **Interférences** : réalisent les opérations

### Pas d'instructions

Contrairement à l'électronique :
- **Pas de programme** : structure = fonction
- **Pas d'horloge** : propagation continue
- **Pas de mémoire** : pas besoin de stocker

### Exemple : multiplication matricielle

```
Y = W · X
```

Réalisation optique :
- **X** : intensités dans lanes d'entrée
- **W** : phases dans MZI mesh (structure fixe)
- **Y** : intensités dans lanes de sortie

La structure du mesh réalise la multiplication.

## Forme et fonction

### Principe fondamental

**La forme détermine la fonction.**

En optique :
- Structure géométrique → fonction computationnelle
- Topologie → logique
- Forme → calcul

### Analogie biologique

En biologie :
- Forme de la protéine → fonction
- Structure de l'ADN → information
- Géométrie → comportement

### Analogie cognitive

En cognition :
- Structure du réseau → fonction cognitive
- Topologie → raisonnement
- Forme → pensée

## Géométrisation du calcul

### Principe

Le calcul devient une **question géométrique** :
- Comment structurer l'espace optique ?
- Comment organiser les chemins ?
- Comment créer les interférences ?

### Avantages

- **Visualisation** : on peut voir le calcul
- **Compréhension** : structure = fonction
- **Optimisation** : améliorer la structure

### Défis

- **Conception** : trouver la bonne structure
- **Fabrication** : réaliser la structure précise
- **Reconfiguration** : changer la structure

## Synthèse

Le calcul structurel représente :
1. **Un nouveau paradigme** : forme au lieu de séquence
2. **Une correspondance naturelle** : structure = fonction
3. **Une efficacité maximale** : pas de calcul explicite
4. **Une vision unifiée** : calcul, nature, cognition

Dans la section suivante, nous explorerons comment les relations deviennent des opérations.

