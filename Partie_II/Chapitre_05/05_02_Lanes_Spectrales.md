# 5.2 — Les Lanes Spectrales (%λ) : dimensions tensorielles de la lumière

## Introduction

La lumière n'a pas seulement une position : elle a une **couleur**, une **longueur d'onde**. Chaque longueur d'onde est un canal indépendant. On peut donc coder un tenseur dans plusieurs couleurs simultanément.

Dans le MML, la notation `%λ` permet d'exprimer cette dimension spectrale naturellement.

## Correspondance fondamentale

### Notation MML → Longueur d'onde

```mml
X%λ1
X%λ2
X%λ3
```

**Signification :**
- Trois dimensions spectrales du même concept X
- Trois longueurs d'onde différentes
- Trois canaux WDM (Wavelength Division Multiplexing)

**Photonique :**
- Chaque `%λi` est un canal dans un multiplex WDM
- Chaque couleur transporte une composante du tenseur
- Plusieurs couleurs cohabitent dans un même waveguide

## Multiplexage spectral

### Principe

Le multiplexage spectral permet :
- **Plusieurs longueurs d'onde** dans un même guide
- **Indépendance** : pas d'interférence entre couleurs
- **Parallélisme** : toutes les couleurs simultanées

### Exemple simple

```mml
[[A%λ1 A%λ2]]
```

**Correspondance optique :**
- 1 waveguide
- 2 longueurs d'onde simultanées
- Tenseur 1×2 (1 lane spatiale × 2 lanes spectrales)

### Exemple complexe

```mml
[[A%λ1 B%λ1 | A%λ2 B%λ2]]
```

**Correspondance optique :**
- 2 waveguides
- Chacun avec 2 longueurs d'onde
- Tenseur 2×2 (2 lanes spatiales × 2 lanes spectrales)

## Dimensions tensorielles

### Tenseur 2D

```mml
[[X%λ1 X%λ2 X%λ3]]
```

= Tenseur [1, 3] (1 lane spatiale × 3 lanes spectrales)

### Tenseur 3D

```mml
[[A%λ1 B%λ1 | A%λ2 B%λ2]]
```

= Tenseur [2, 2] (2 lanes spatiales × 2 lanes spectrales)

### Tenseur 4D

```mml
[[A%λ1 B%λ1 C%λ1 | A%λ2 B%λ2 C%λ2]]
```

= Tenseur [3, 2] (3 lanes spatiales × 2 lanes spectrales)

## Opérations spectrales

### Filtrage spectral

```mml
[[Signal%λ1 Signal%λ2 Signal%λ3]]
   -> {SpectralFilter}
   [[Filtered%λ1 Filtered%λ2]]
```

**Correspondance optique :**
- Filtre spectral sélectif
- Garde seulement λ1 et λ2
- Rejette λ3

### Transformation spectrale

```mml
[[Input%λ1 Input%λ2]]
   -> {SpectralTransform}
   [[Output%λ1 Output%λ2]]
```

**Correspondance optique :**
- Transformation dans le domaine spectral
- Chaque longueur d'onde transformée indépendamment
- Résultat dans les mêmes longueurs d'onde

## Indépendance spectrale

### Principe

Les longueurs d'onde ne se mélangent pas :
- **Cohérence différente** : chaque λ a sa propre cohérence
- **Pas d'interférence** : entre longueurs d'onde différentes
- **Propagation indépendante** : chaque λ suit son chemin

### Avantage

Cette indépendance permet :
- **Parallélisme total** : toutes les λ simultanées
- **Pas de synchronisation** : chaque λ indépendante
- **Scalabilité** : ajouter des λ sans complexité

## Longueurs d'onde typiques

### Télécom

- **1310 nm** : fenêtre O (Original)
- **1550 nm** : fenêtre C (Conventional)
- **850 nm** : courte distance

### Photonique computationnelle

- **1310 nm** : standard
- **1550 nm** : faible perte
- **850 nm** : visible (détection facile)

### Multiplexage dense

- **DWDM** : Dense WDM, espacement ~0.8 nm
- **Jusqu'à 64 canaux** : dans une fenêtre
- **Jusqu'à 160 canaux** : sur toute la bande C+L

## Capacité tensorielle

### Exemple : 64 lanes × 64 λ

```mml
[[Tensor[64,64]]]
```

**Correspondance optique :**
- 64 waveguides
- Chacun avec 64 longueurs d'onde
- Tenseur 64×64 = 4096 dimensions simultanées

**Capacité :**
- **4096 opérations** en parallèle
- **Pas de séquence** nécessaire
- **Calcul instantané**

## Applications

### Attention multi-têtes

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

Chaque tête d'attention sur une longueur d'onde différente.

### Convolution multi-échelle

```mml
{Scale1}
   [[Image%λ1]]
      -> {Conv}
      [[Features%λ1]]

{Scale2}
   [[Image%λ2]]
      -> {Conv}
      [[Features%λ2]]
```

Convolutions à différentes échelles sur différentes longueurs d'onde.

## Limitations

### Bande passante

- **Largeur de bande** : limitée par les composants
- **Espacement** : minimum entre λ pour éviter interférences
- **Dispersion** : différente pour chaque λ

### Complexité

- **WDM mux/demux** : nécessaires pour séparer les λ
- **Stabilisation** : chaque λ doit être stable
- **Calibration** : plus complexe avec plus de λ

## Synthèse

Les lanes spectrales dans le MML permettent :

| MML | Photonique | Capacité |
|-----|-----------|----------|
| `%λ1` | 1 longueur d'onde | 1 dimension |
| `%λ1 %λ2` | 2 longueurs d'onde | 2 dimensions |
| `%λ1..λ64` | 64 longueurs d'onde | 64 dimensions |

**Avantages :**
- Parallélisme massif
- Indépendance totale
- Scalabilité facile

**Correspondance :**
- Notation `%λ` ↔ canal WDM
- Bloc avec `%λ` ↔ tenseur spectral
- Opérations ↔ transformations spectrales

Dans la section suivante, nous explorerons la phase comme nuance cognitive.

