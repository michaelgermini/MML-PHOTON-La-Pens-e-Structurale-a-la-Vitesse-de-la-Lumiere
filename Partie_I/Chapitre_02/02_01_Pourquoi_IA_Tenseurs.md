# 2.1 — Pourquoi l'IA repose sur les tenseurs

## Introduction

Avant même de plonger dans la photonique, il faut répondre à une question simple : **Pourquoi toute intelligence artificielle moderne manipule-t-elle des tenseurs ?**

Parce qu'un tenseur est, par définition, une structure multidimensionnelle de relations. L'intelligence n'est pas une suite de nombres. L'intelligence est un réseau de connexions internes, une trame qui associe, pondère, compare, transforme.

## Définition d'un tenseur

### Notion mathématique

Un tenseur est une généralisation multidimensionnelle :
- **Scalaire** : tenseur d'ordre 0 (un nombre)
- **Vecteur** : tenseur d'ordre 1 (une liste de nombres)
- **Matrice** : tenseur d'ordre 2 (un tableau 2D)
- **Cube** : tenseur d'ordre 3 (un tableau 3D)
- **Hyper-tenseur** : tenseur d'ordre n (n dimensions)

### Notation

Un tenseur T de dimensions [d₁, d₂, ..., dₙ] :
```
T[i₁, i₂, ..., iₙ]
```

Où chaque index iⱼ parcourt la dimension j.

## Pourquoi l'IA utilise des tenseurs

### Représentation du réel

Le monde réel est multidimensionnel :
- **Image** : hauteur × largeur × couleurs (3D)
- **Vidéo** : hauteur × largeur × couleurs × temps (4D)
- **Texte** : séquence × embedding (2D)
- **Son** : temps × fréquences (2D)

Les tenseurs capturent naturellement cette multidimensionnalité.

### Réseaux de neurones

Un réseau neuronal est fondamentalement tensoriel :
- **Couche d'entrée** : tenseur d'ordre 1 (vecteur)
- **Couches cachées** : tenseurs d'ordre 2 (matrices)
- **Poids** : tenseurs d'ordre 2 (matrices de connexions)
- **Sortie** : tenseur d'ordre 1 (vecteur)

### Opérations tensorielles

Les opérations fondamentales de l'IA sont tensorielles :
- **Multiplication matricielle** : Y = W·X
- **Convolution** : Y = X * K (produit de convolution)
- **Contraction** : réduction de dimensions
- **Produit tensoriel** : combinaison de dimensions

## Exemples concrets

### Vision par ordinateur

**Image RGB** :
```
Image[hauteur, largeur, 3]
```

**Convolution** :
```
Feature[hauteur', largeur', canaux] = Conv(Image, Kernel)
```

**Réseau complet** :
```
Image → Conv1 → Conv2 → ... → Classification
```

Tout est tensoriel.

### Traitement du langage

**Embedding de mots** :
```
Mot[i] → Vecteur[dim_embedding]
```

**Séquence** :
```
Texte[longueur, dim_embedding]
```

**Attention** :
```
Attention(Q[seq, dim], K[seq, dim], V[seq, dim])
```

Tout est tensoriel.

### Recommandation

**Matrice utilisateur-item** :
```
Rating[utilisateurs, items]
```

**Factorisation** :
```
Rating ≈ U[utilisateurs, facteurs] · I[items, facteurs]ᵀ
```

Tout est tensoriel.

## Avantages computationnels

### Parallélisation naturelle

Les opérations tensorielles sont naturellement parallèles :
- Chaque dimension peut être traitée indépendamment
- Les opérations élémentaires sont indépendantes
- Le parallélisme est massif

### Efficacité mémoire

Les tenseurs permettent :
- Stockage compact (tableaux contigus)
- Accès efficace (localité spatiale)
- Opérations vectorisées (SIMD)

### Expressivité

Les tenseurs permettent d'exprimer :
- Relations complexes entre dimensions
- Transformations multidimensionnelles
- Structures hiérarchiques

## Limites de l'électronique pour les tenseurs

### Séquentialité

Même avec parallélisation :
- Les opérations restent séquentielles dans le temps
- La latence s'accumule
- Les goulots d'étranglement apparaissent

### Consommation

Les opérations tensorielles sont coûteuses :
- Multiplications matricielles : O(n³)
- Convolutions : O(n²·k²)
- Attention : O(n²·d)

### Limitations matérielles

- Mémoire limitée (bande passante)
- Calcul limité (throughput)
- Énergie limitée (puissance)

## La photonique comme solution

### Parallélisme naturel

La photonique permet :
- Dimensions spatiales parallèles (lanes)
- Dimensions spectrales parallèles (λ)
- Dimensions temporelles parallèles (modulation)
- Calcul simultané de toutes les dimensions

### Efficacité

- Latence minimale (propagation uniquement)
- Consommation faible (propagation passive)
- Throughput élevé (parallélisme massif)

### Correspondance naturelle

Les tenseurs correspondent naturellement aux structures optiques :
- Dimensions spatiales ↔ lanes optiques
- Dimensions spectrales ↔ longueurs d'onde
- Dimensions temporelles ↔ modulations

## Synthèse

L'IA repose sur les tenseurs parce que :
1. Le réel est multidimensionnel
2. Les réseaux neuronaux sont tensoriels
3. Les opérations fondamentales sont tensorielles
4. Les tenseurs permettent parallélisation et expressivité

La photonique est la technologie idéale pour les tenseurs parce que :
1. Parallélisme naturel multidimensionnel
2. Efficacité énergétique maximale
3. Correspondance structurelle directe

Dans la section suivante, nous explorerons comment le réel lui-même est tensoriel.

