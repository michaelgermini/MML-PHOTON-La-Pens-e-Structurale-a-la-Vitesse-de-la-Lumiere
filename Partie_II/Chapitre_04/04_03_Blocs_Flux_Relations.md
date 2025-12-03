# 4.3 — Blocs, flux, relations : l'alphabet minimal

## Introduction

Le MML ne cherche pas à être verbeux. Il cherche à être **structurant**. Chaque symbole n'est pas un caractère : c'est une brique ontologique.

## Les blocs comme nœuds

### Concept

Un bloc MML représente une **entité pleine**, pas un simple conteneur.

### En architecture photonique

Un bloc = un ensemble de voies optiques :
- **Bloc simple** `[[A]]` : 1 waveguide
- **Bloc multiple** `[[A B C]]` : 3 waveguides parallèles
- **Bloc tensoriel** `[[A%λ1 A%λ2]]` : 1 waveguide, 2 longueurs d'onde

### En architecture cognitive

Un bloc = un concept :
- **Bloc simple** : concept unique
- **Bloc multiple** : ensemble de concepts
- **Bloc structuré** : réseau de concepts

### Propriétés

Un bloc possède :
- **Identité** : nom ou référence
- **Structure interne** : éléments contenus
- **Relations externes** : liens avec autres blocs

## Les flux comme chemins

### Concept

Un flux n'est pas une "flèche graphique". C'est un **pont structurel** qui matérialise :
- Une transformation
- Un transfert
- Un raisonnement
- Une transition

### Types de flux

#### Flux unidirectionnel `->`

```mml
A -> B
```

**Sémantique :**
- A influence B
- Propagation de A vers B
- Transformation unidirectionnelle

**Photonique :**
- Guide d'onde simple
- Propagation directe
- Transmission d'intensité

#### Flux bidirectionnel `<->`

```mml
A <-> B
```

**Sémantique :**
- A et B s'influencent mutuellement
- Interaction réciproque
- Résonance

**Photonique :**
- Coupleur symétrique
- Interférence bidirectionnelle
- MZI (Mach-Zehnder Interferometer)

#### Flux parallèle `::`

```mml
A :: B
```

**Sémantique :**
- A et B coexistent
- Partage d'espace
- Couplage

**Photonique :**
- Directional coupler
- Zone de mélange
- Beam splitter

### Propriétés des flux

Un flux possède :
- **Direction** : unidirectionnel ou bidirectionnel
- **Intensité** : force de la relation
- **Phase** : nuance de la transformation

## Les relations comme opérations

### Principe fondamental

**Toute relation produit une transformation.**

### Relation `->` comme transmission

```mml
A -> B
```

Réalise :
- **Transmission** : B = T · A
- **Propagation** : A se propage vers B
- **Transformation** : A devient B

### Relation `<->` comme interférence

```mml
A <-> B
```

Réalise :
- **Interférence** : I = |A + B·e^(iφ)|²
- **Mélange** : A et B se combinent
- **Synthèse** : résultat émergent

### Relation `::` comme couplage

```mml
A :: B
```

Réalise :
- **Couplage** : matrice unitaire 2×2
- **Mélange** : A et B se mélangent
- **Distribution** : énergie partagée

## Combinaisons structurelles

### Séquence de flux

```mml
A -> B -> C
```

**Sémantique :**
- Chaîne de transformations
- Propagation séquentielle
- Composition de fonctions

**Photonique :**
```
A ──▶ Guide ──▶ B ──▶ Guide ──▶ C
```

### Flux parallèles

```mml
A -> B₁
A -> B₂
A -> B₃
```

**Sémantique :**
- Divergence
- Distribution
- Parallélisme

**Photonique :**
```
A ──▶ Splitter ──▶ B₁
    └─▶ B₂
    └─▶ B₃
```

### Flux convergents

```mml
A₁ -> C
A₂ -> C
A₃ -> C
```

**Sémantique :**
- Convergence
- Accumulation
- Synthèse

**Photonique :**
```
A₁ ──┐
A₂ ──┼──▶ Combiner ──▶ C
A₃ ──┘
```

## Blocs et flux ensemble

### Structure de base

```mml
[[A B]]
   -> [[C D]]
```

**Sémantique :**
- Bloc d'entrée : A, B
- Bloc de sortie : C, D
- Transformation : multiplication matricielle

**Photonique :**
- 2 lanes d'entrée
- 2 lanes de sortie
- MZI mesh réalise la transformation

### Structure complexe

```mml
{Region}
   [[A%λ1 A%λ2]]
      -> {Mesh}
         [[B%λ1 B%λ2]]
```

**Sémantique :**
- Région fonctionnelle
- Entrée : 2 lanes × 2 λ
- Transformation par Mesh
- Sortie : 2 lanes × 2 λ

## Relations et phases

### Phase comme nuance

```mml
A(π/2) -> B
```

**Sémantique :**
- A avec nuance π/2
- Transformation avec rotation
- B = e^(iπ/2) · A

### Phase comme signe

```mml
A(π) -> B
```

**Sémantique :**
- A inversé
- Transformation avec inversion
- B = -A

## Relations et tenseurs

### Blocs comme tenseurs

```mml
[[A B C]]
```

Représente un tenseur d'ordre 1 (vecteur) avec 3 éléments.

### Relations entre tenseurs

```mml
[[A B]] -> [[C D]]
```

Représente une multiplication matricielle 2×2 :
```
[C]   [M₁₁  M₁₂] [A]
[D] = [M₂₁  M₂₂] [B]
```

### Relations multidimensionnelles

```mml
[[A%λ1 A%λ2]] -> [[B%λ1 B%λ2]]
```

Représente une transformation tensorielle :
- Dimensions spatiales : 2 lanes
- Dimensions spectrales : 2 longueurs d'onde
- Transformation : 2×2×2

## Synthèse

Les blocs, flux et relations forment l'alphabet minimal du MML :

| Élément | Rôle | Correspondance Photonique |
|--------|------|--------------------------|
| **Bloc** `[[ ]]` | Entité structurelle | Lanes optiques |
| **Flux** `->` | Transformation | Guide d'onde |
| **Relation** `<->` | Interaction | Interférence |
| **Couplage** `::` | Mélange | Coupleur |
| **Phase** `( )` | Nuance | Phase shifter |
| **Spectre** `%λ` | Dimension | Longueur d'onde |

Ces éléments permettent d'exprimer des structures complexes avec une syntaxe minimale.

Dans la section suivante, nous explorerons la tensorisation native du MML.

