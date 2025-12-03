# 4.4 — Tensorisation native

## Introduction

L'un des génies du MML est d'avoir prévu naturellement la tensorisation. La photonique fonctionne en dimensions spatiales, spectrales, temporelles, de phase. Le MML peut décrire ces dimensions sans aucune syntaxe additionnelle, car il est intrinsèquement structurel.

## Dimensions multiples

### Dimension spatiale

#### Syntaxe

```mml
[[A B C]]
```

**Signification :**
- Trois lanes parallèles
- Trois dimensions spatiales
- Tenseur d'ordre 1 avec 3 éléments

**Photonique :**
- 3 waveguides parallèles
- 3 canaux spatiaux indépendants

#### Exemple

```mml
[[X₁ X₂ X₃]]
   -> {Matrix}
   [[Y₁ Y₂ Y₃]]
```

Réalise une multiplication matricielle 3×3.

### Dimension spectrale

#### Syntaxe

```mml
A%λ1
A%λ2
A%λ3
```

**Signification :**
- Trois longueurs d'onde
- Trois dimensions spectrales
- Trois canaux WDM

**Photonique :**
- Même waveguide
- Trois longueurs d'onde simultanées
- Multiplexage spectral

#### Exemple

```mml
[[X%λ1 X%λ2 X%λ3]]
   -> {Filter}
   [[Y%λ1 Y%λ2 Y%λ3]]
```

Filtre spectral sur 3 longueurs d'onde.

### Dimension combinée

#### Syntaxe

```mml
[[A%λ1 B%λ1 | A%λ2 B%λ2]]
```

**Signification :**
- 2 lanes spatiales
- 2 longueurs d'onde
- Tenseur 2×2

**Photonique :**
- 2 waveguides
- Chacun avec 2 longueurs d'onde
- Tenseur 2×2 complet

#### Exemple

```mml
[[X%λ1 Y%λ1 | X%λ2 Y%λ2]]
   -> {TensorMesh}
   [[U%λ1 V%λ1 | U%λ2 V%λ2]]
```

Transformation tensorielle 2×2.

## Tensorisation spatiale

### Principe

Les blocs parallèles créent des dimensions spatiales :

```mml
[[A B C D]]
```

= 4 dimensions spatiales.

### Opérations spatiales

#### Multiplication matricielle

```mml
[[X₁ X₂ X₃]]
   -> {Matrix3x3}
   [[Y₁ Y₂ Y₃]]
```

Réalise :
```
[Y₁]   [M₁₁  M₁₂  M₁₃] [X₁]
[Y₂] = [M₂₁  M₂₂  M₂₃] [X₂]
[Y₃]   [M₃₁  M₃₂  M₃₃] [X₃]
```

#### Convolution spatiale

```mml
{Image}
   [[Pixels]]
      -> {Conv}
      [[Features]]
```

Convolution spatiale sur une image.

## Tensorisation spectrale

### Principe

Les longueurs d'onde créent des dimensions spectrales :

```mml
[[A%λ1 A%λ2 A%λ3 A%λ4]]
```

= 4 dimensions spectrales.

### Opérations spectrales

#### Filtrage spectral

```mml
[[Signal%λ1 Signal%λ2 Signal%λ3]]
   -> {SpectralFilter}
   [[Filtered%λ1 Filtered%λ2 Filtered%λ3]]
```

Filtre chaque longueur d'onde indépendamment.

#### Transformation spectrale

```mml
[[Input%λ1 Input%λ2]]
   -> {SpectralTransform}
   [[Output%λ1 Output%λ2]]
```

Transformation dans le domaine spectral.

## Tensorisation contextuelle

### Principe

Les régions créent des contextes fonctionnels :

```mml
{Context1}
   [[A]]
      -> [[B]]

{Context2}
   [[A]]
      -> [[C]]
```

Même entrée A, contextes différents, résultats différents.

### Exemple : Attention multi-têtes

```mml
{Head1}
   [[Q%λ1 K%λ1]]
      <-> [[V%λ1]]

{Head2}
   [[Q%λ2 K%λ2]]
      <-> [[V%λ2]]

{Head3}
   [[Q%λ3 K%λ3]]
      <-> [[V%λ3]]
```

Trois têtes d'attention en parallèle, chacune sur une longueur d'onde différente.

## Tenseurs d'ordre supérieur

### Tenseur 3D

```mml
[[A%λ1 B%λ1 | A%λ2 B%λ2]]
```

= Tenseur [2, 2] (2 lanes × 2 λ)

### Tenseur 4D

```mml
{Time1}
   [[A%λ1 B%λ1 | A%λ2 B%λ2]]

{Time2}
   [[A%λ1 B%λ1 | A%λ2 B%λ2]]
```

= Tenseur [2, 2, 2] (2 lanes × 2 λ × 2 temps)

### Notation compacte

Pour des tenseurs complexes, on peut utiliser :

```mml
[[Tensor[2,2,4]]]
```

Où [2,2,4] spécifie les dimensions.

## Avantages de la tensorisation native

### Expressivité

Le MML peut exprimer :
- **Tenseurs de tout ordre** : sans syntaxe additionnelle
- **Dimensions multiples** : spatiales, spectrales, temporelles
- **Structures complexes** : naturellement

### Correspondance optique

Chaque dimension MML correspond directement à une dimension optique :
- **Spatiale** → lanes
- **Spectrale** → λ
- **Temporelle** → modulation
- **Contextuelle** → régions

### Compilation directe

La tensorisation MML se compile directement en structure optique :
- Pas de transformation complexe
- Correspondance 1:1
- Compilation simple

## Exemples avancés

### Réseau de neurones

```mml
{Layer1}
   [[Input%λ1 Input%λ2]]
      -> {Weight1}
      [[Hidden1%λ1 Hidden1%λ2]]

{Layer2}
   [[Hidden1%λ1 Hidden1%λ2]]
      -> {Weight2}
      [[Output%λ1 Output%λ2]]
```

Réseau à 2 couches avec tensorisation spectrale.

### Transformer

```mml
{MultiHeadAttention}
   [[Q%λ1..λ8 K%λ1..λ8]]
      <-> [[V%λ1..λ8]]
         -> {FeedForward}
         [[Output%λ1..λ8]]
```

Transformer avec 8 têtes d'attention (8 longueurs d'onde).

## Synthèse

La tensorisation native du MML permet :
1. **Expressivité maximale** : tenseurs de tout ordre
2. **Correspondance naturelle** : MML ↔ optique
3. **Compilation directe** : pas de transformation
4. **Simplicité** : syntaxe minimale

Le MML est intrinsèquement tensoriel, ce qui en fait le langage idéal pour la photonique computationnelle.

Dans la section suivante, nous explorerons les vents structurels dans le MML.

