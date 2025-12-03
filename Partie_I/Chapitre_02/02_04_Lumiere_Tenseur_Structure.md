# 2.4 — Lumière × Tenseur = Structure

## Introduction

Là où la photonique devient révolutionnaire, c'est que la lumière manipule des tenseurs naturellement. Les longueurs d'onde = une dimension, les voies spatiales = une dimension, les phases locales = une dimension, les modulations temporelles = une dimension.

En assemblant ces éléments, on obtient un super-tenseur optique, dont la propagation devient l'exécution d'un calcul.

## Correspondance naturelle

### Dimensions tensorielles ↔ Dimensions optiques

| Dimension Tensorielle | Dimension Optique |
|---------------------|-------------------|
| Spatiale (i) | Lanes optiques |
| Spectrale (j) | Longueurs d'onde (λ) |
| Temporelle (k) | Modulations temporelles |
| Phase (l) | Phases optiques |

### Encodage direct

Un tenseur T[i, j, k] peut être encodé comme :
```
T[i, j, k] → Optique[lane_i, λ_j, modulation_k]
```

Toutes les dimensions sont **simultanées**.

## Structure optique = Structure tensorielle

### Principe fondamental

La **structure géométrique** d'un réseau optique correspond directement à la **structure mathématique** d'un tenseur.

### Exemple : matrice 4×4

Une matrice W[4, 4] correspond à :
- **4 lanes d'entrée** : dimensions spatiales
- **4 lanes de sortie** : dimensions spatiales
- **Réseau MZI** : réalise les coefficients wᵢⱼ

```
┌─────┐     ┌──────────┐     ┌─────┐
│ X₁  │────▶│          │────▶│ Y₁  │
│ X₂  │────▶│   MZI    │────▶│ Y₂  │
│ X₃  │────▶│   Mesh   │────▶│ Y₃  │
│ X₄  │────▶│          │────▶│ Y₄  │
└─────┘     └──────────┘     └─────┘
```

### Exemple : tenseur 3D

Un tenseur T[4, 4, 8] correspond à :
- **4 lanes spatiales** : dimensions i, j
- **8 longueurs d'onde** : dimension k
- **Réseau optique** : réalise les opérations

## Propagation = Exécution

### Principe

La **propagation** de la lumière dans une structure optique **exécute** automatiquement l'opération tensorielle correspondante.

### Pas d'instructions

Contrairement à l'électronique :
- **Pas de séquence** : toutes les opérations simultanées
- **Pas d'horloge** : propagation continue
- **Pas de programme** : structure = fonction

### Calcul instantané

Le calcul se fait pendant la propagation :
- **Latence** : seulement temps de propagation (~ps)
- **Throughput** : limité seulement par fréquence de modulation
- **Énergie** : minimale (propagation passive)

## Tenseurs lumineux vivants

### Concept

Un **tenseur lumineux** est :
- Un tenseur encodé dans la lumière
- Qui se propage dans une structure
- Qui se transforme par interférence
- Qui produit un résultat

### Propriétés

Un tenseur lumineux :
- **Vit** : se propage, interfère, se transforme
- **Évolue** : change pendant la propagation
- **Interagit** : interfère avec d'autres tenseurs
- **Émerge** : produit des résultats nouveaux

### Analogie biologique

Comme une cellule :
- **Structure** : géométrie optique
- **Fonction** : opération tensorielle
- **Vie** : propagation lumineuse
- **Évolution** : transformation continue

## Exemples concrets

### Multiplication matricielle

```
Y = W · X
```

Réalisation optique :
- **X** : intensités dans lanes d'entrée
- **W** : phases dans MZI mesh
- **Y** : intensités dans lanes de sortie

Propagation unique = calcul complet.

### Convolution

```
Y = X * K
```

Réalisation optique :
- **X** : signal spatial
- **K** : noyau de convolution (masque optique)
- **Y** : signal résultant

Diffraction naturelle = convolution.

### Attention

```
Attention(Q, K, V) = softmax(QKᵀ) V
```

Réalisation optique :
- **Q, K** : interférence croisée
- **softmax** : normalisation (optique ou électronique)
- **V** : pondération finale

Interférence croisée = attention.

## Structure MML

### Langage structurel

Le MML permet d'exprimer directement les structures tensorielles :

```mml
[[X%λ1 X%λ2]]
   -> {TensorMesh}
   [[Y%λ1 Y%λ2]]
```

- **[[X%λ1 X%λ2]]** : tenseur d'entrée (2 lanes × 2 λ)
- **{TensorMesh}** : réseau de calcul tensoriel
- **[[Y%λ1 Y%λ2]]** : tenseur de sortie

### Compilation

Le compilateur MML → Optique :
1. Parse la structure MML
2. Identifie les dimensions (spatiales, spectrales)
3. Génère la topologie optique correspondante
4. La lumière exécute instantanément

## Avantages de l'union

### Parallélisme total

- **Toutes les dimensions** simultanées
- **Toutes les opérations** parallèles
- **Pas de séquence** nécessaire

### Efficacité maximale

- **Latence minimale** : propagation uniquement
- **Énergie minimale** : propagation passive
- **Throughput maximal** : parallélisme massif

### Correspondance naturelle

- **Structure optique** = structure tensorielle
- **Propagation** = exécution
- **Interférence** = contraction

## Synthèse

L'union lumière × tenseur = structure crée :

1. **Un nouveau paradigme** : calcul par structure
2. **Une nouvelle vitesse** : limitée seulement par c
3. **Une nouvelle efficacité** : propagation passive
4. **Une nouvelle expressivité** : MML comme langage

La lumière devient un **tenseur vivant** qui pense en se propageant.

Dans le chapitre suivant, nous explorerons les principes fondamentaux du calcul structurel.

