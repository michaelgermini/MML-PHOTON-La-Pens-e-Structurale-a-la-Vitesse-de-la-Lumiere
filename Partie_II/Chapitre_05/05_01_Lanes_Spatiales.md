# 5.1 — Les Lanes Spatiales : dimensions du MML dans l'espace réel

## Introduction

Une puce photonique est traversée par des lignes optiques appelées **waveguides** (guides d'onde). Elles sont les canaux par lesquels la lumière se déplace.

Dans le MML, les blocs parallèles correspondent directement à ces lanes spatiales.

## Correspondance fondamentale

### Bloc MML → Lane optique

```mml
[[A]]
```

**Correspondance :**
- 1 élément dans bloc = 1 waveguide
- Bloc simple = lane unique

**Photonique :**
- 1 guide d'onde
- 1 canal spatial

### Bloc multiple → Lanes multiples

```mml
[[A B C]]
```

**Correspondance :**
- 3 éléments = 3 waveguides parallèles
- Bloc multiple = lanes parallèles

**Photonique :**
- 3 guides d'onde parallèles
- 3 canaux spatiaux indépendants

## Structure spatiale

### Indentation comme hiérarchie

```mml
[[A]]
   -> [[B C]]
```

**Correspondance optique :**
- Lane A se divise en 2 lanes B et C
- Splitter optique
- Distribution spatiale

**Schéma optique :**
```
A ──▶ Splitter ──▶ B
                 └─▶ C
```

### Blocs parallèles

```mml
[[A B]]
```

**Correspondance optique :**
- 2 lanes parallèles
- Pas d'interaction directe
- Indépendance spatiale

**Schéma optique :**
```
A ──▶ Lane 1
B ──▶ Lane 2
```

## Opérations spatiales

### Multiplication matricielle

```mml
[[X₁ X₂]]
   -> {Matrix}
   [[Y₁ Y₂]]
```

**Correspondance optique :**
- 2 lanes d'entrée
- MZI mesh réalise la matrice
- 2 lanes de sortie

**Schéma optique :**
```
X₁ ──┐
     ├──▶ MZI Mesh ──▶ Y₁
X₂ ──┘              └─▶ Y₂
```

### Convolution spatiale

```mml
{Image}
   [[Pixels]]
      -> {Conv}
      [[Features]]
```

**Correspondance optique :**
- Signal spatial en entrée
- Masque de convolution optique
- Features en sortie

## Dimensions spatiales

### 1D : Vecteur

```mml
[[A B C D]]
```

= 4 dimensions spatiales (vecteur)

### 2D : Matrice

```mml
[[A B]]
[[C D]]
```

= 2×2 dimensions spatiales (matrice)

**Correspondance optique :**
- 2×2 mesh optique
- 4 lanes organisées en grille

### 3D : Cube

```mml
[[A B]]
[[C D]]
[[E F]]
```

= 3×2 dimensions spatiales

**Correspondance optique :**
- 3×2 mesh optique
- 6 lanes organisées en volume

## Routage spatial

### Splitter

```mml
A -> B
A -> C
```

**Correspondance optique :**
- 1 lane se divise en 2
- Y-splitter ou directional coupler
- Distribution d'énergie

### Combiner

```mml
A -> C
B -> C
```

**Correspondance optique :**
- 2 lanes convergent vers 1
- Combiner optique
- Sommation d'intensités

### Crossbar

```mml
[[A B]]
   -> {Permute}
   [[B A]]
```

**Correspondance optique :**
- Crossbar optique
- Permutation de lanes
- Routage configurable

## Limitations spatiales

### Densité

- **Limite physique** : espace sur puce
- **Croisements** : difficulté de routage
- **Pertes** : longueur des chemins

### Scalabilité

- **N lanes** : jusqu'à ~1000 lanes pratiques
- **Organisation** : nécessite structure hiérarchique
- **Optimisation** : minimiser croisements

## Synthèse

Les lanes spatiales dans le MML correspondent directement aux waveguides optiques :

| MML | Photonique |
|-----|-----------|
| `[[A]]` | 1 waveguide |
| `[[A B C]]` | 3 waveguides parallèles |
| Indentation | Hiérarchie spatiale |
| Blocs parallèles | Lanes indépendantes |

Cette correspondance permet une compilation directe MML → topologie optique.

Dans la section suivante, nous explorerons les lanes spectrales.

