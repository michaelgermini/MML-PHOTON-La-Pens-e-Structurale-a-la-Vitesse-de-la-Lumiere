# 1.3 — Pourquoi la lumière calcule

## Introduction : de la physique au calcul

Une interférence n'est pas seulement un motif. C'est l'opération mathématique la plus primitive du monde : la combinaison linéaire de deux amplitudes pondérées par leur phase.

Autrement dit :
- **Toute interférence est une multiplication.**
- **Toute propagation est un calcul.**

Si l'on assemble des milliers d'interférences dans une géométrie précise, alors la lumière réalise :
- une matrice,
- une contraction tensorielle,
- une convolution,
- un raisonnement structurel.

**Sans instructions. Sans temps séquentiel. En une seule étape.**

## L'interférence comme opération mathématique

### Addition d'ondes

Lorsque deux ondes E₁ et E₂ se superposent :
```
E_total = E₁ + E₂
```

En termes d'intensité :
```
I_total = |E₁ + E₂|² = |E₁|² + |E₂|² + 2Re(E₁E₂*)
```

Où E₂* est le conjugué complexe de E₂.

### Cas particulier : ondes cohérentes

Si les ondes sont cohérentes (même fréquence, phase stable) :
```
E₁ = A₁·e^(i(ωt + ϕ₁))
E₂ = A₂·e^(i(ωt + ϕ₂))
```

Alors :
```
I_total = A₁² + A₂² + 2A₁A₂·cos(ϕ₁ - ϕ₂)
```

### Interprétation computationnelle

Cette équation réalise une **opération mathématique** :
- **A₁² + A₂²** : somme des intensités individuelles
- **2A₁A₂·cos(Δϕ)** : terme d'interférence dépendant de la différence de phase

Si on contrôle les phases ϕ₁ et ϕ₂, on contrôle le résultat de l'interférence.

## Multiplication matricielle par interférence

### Principe fondamental

Un réseau d'interférences peut réaliser une **multiplication matricielle** :

```
Y = W·X
```

Où :
- **X** : vecteur d'entrée (intensités lumineuses)
- **W** : matrice de poids (coefficients d'interférence)
- **Y** : vecteur de sortie (intensités résultantes)

### Réalisation optique

Dans un réseau d'interféromètres Mach-Zehnder (MZI) :

1. **Entrée X** : chaque composante xᵢ est encodée comme intensité lumineuse
2. **Matrice W** : chaque coefficient wᵢⱼ est réalisé par un MZI avec phase contrôlée
3. **Sortie Y** : chaque composante yⱼ est mesurée comme intensité résultante

### Exemple : multiplication 2×2

```
[y₁]   [w₁₁  w₁₂] [x₁]
[y₂] = [w₂₁  w₂₂] [x₂]
```

Réalisation optique :
```
┌─────┐     ┌──────────┐     ┌─────┐
│ x₁  │────▶│  MZI    │────▶│ y₁  │
│     │     │  Mesh   │     │     │
│ x₂  │────▶│         │────▶│ y₂  │
└─────┘     └──────────┘     └─────┘
```

Les MZI sont programmés pour réaliser les coefficients wᵢⱼ.

## Contraction tensorielle par propagation

### Tenseurs multidimensionnels

Un tenseur T de dimensions [n₁, n₂, n₃] peut être encodé optiquement :
- **Dimension spatiale** : n₁ lanes optiques
- **Dimension spectrale** : n₂ longueurs d'onde
- **Dimension temporelle** : n₃ modulations temporelles

### Contraction

Une contraction tensorielle :
```
T'[i,j] = Σₖ T[i,k]·W[k,j]
```

Peut être réalisée par :
1. **Encodage** : T dans lanes spatiales × spectrales
2. **Propagation** : à travers un réseau d'interférences
3. **Mesure** : T' en sortie

### Avantage : parallélisme total

Toutes les contractions se font **simultanément** :
- Pas de boucle sur k
- Pas de séquence
- Propagation unique = calcul complet

## Convolution par diffraction

### Principe

Une convolution discrète :
```
y[n] = Σₖ x[k]·h[n-k]
```

Peut être réalisée optiquement par :
- **Diffraction** : la lumière se propage et se diffracte
- **Filtrage spatial** : masques ou réseaux diffractifs
- **Mesure** : intensité résultante

### Avantage optique

La convolution devient une **opération spatiale** :
- Pas de calcul explicite
- Propagation naturelle
- Efficacité maximale

## Attention : interférence croisée

### Mécanisme d'attention

L'attention dans les Transformers :
```
Attention(Q,K,V) = softmax(QKᵀ)·V
```

Peut être réalisée optiquement :

1. **QKᵀ** : interférence croisée entre Q et K
2. **softmax** : normalisation optique (ou électronique)
3. **·V** : pondération finale par V

### Réalisation

```
┌───┐     ┌──────────┐
│ Q │────▶│         │
│   │     │  Cross  │────▶ softmax ───▶ V ───▶ Output
│ K │────▶│Interf.  │
└───┘     └──────────┘
```

L'interférence croisée réalise naturellement le produit QKᵀ.

## Calcul passif vs actif

### Calcul passif

Dans un réseau optique **passif** :
- **Pas de commutation** : structure fixe
- **Pas d'horloge** : propagation continue
- **Pas d'énergie** : seulement pour lasers et détection

Le calcul se fait **automatiquement** lors de la propagation.

### Calcul actif

Pour la reconfiguration :
- **Modulateurs** : changent les phases/amplitudes
- **Électronique** : contrôle les modulateurs
- **Énergie** : nécessaire pour la reconfiguration

Mais une fois configuré, le calcul reste passif.

## Avantages computationnels

### Vitesse

- **Latence** : picosecondes (propagation uniquement)
- **Throughput** : limité seulement par la fréquence de modulation
- **Pas d'horloge** : pas de limite de fréquence

### Énergie

- **Propagation passive** : consommation quasi-nulle
- **Seulement lasers + détection** : quelques milliwatts
- **Efficacité** : 100-1000 TOPS/W (vs 1-10 pour GPU)

### Parallélisme

- **Dimensions multiples** : spatiales × spectrales × temporelles
- **Calcul simultané** : toutes les opérations en parallèle
- **Pas de goulot d'étranglement** : communication instantanée

## Limitations actuelles

### Non-linéarités

Les opérations **linéaires** sont faciles :
- Multiplications matricielles ✅
- Contractions tensorielles ✅
- Convolutions ✅

Les opérations **non-linéaires** sont difficiles :
- Activations (ReLU, sigmoid) ❌
- Softmax ❌
- Normalisations ❌

**Solution** : architectures hybrides (optique + électronique)

### Précision

- **Analogique** : précision limitée par le bruit
- **Typiquement** : 8-16 bits
- **Comparé à** : 32-64 bits en numérique

**Impact** : acceptable pour beaucoup d'applications IA

### Programmabilité

- **Reconfiguration lente** : millisecondes
- **Structure fixe** : une fois fabriquée
- **Flexibilité limitée** : matrices pré-programmées

**Solution** : architectures reconfigurables avec modulateurs rapides

## Synthèse : pourquoi la lumière calcule

La lumière calcule parce que :

1. **L'interférence est une opération mathématique** : addition pondérée automatique
2. **La propagation est un calcul** : structure détermine résultat
3. **Le parallélisme est naturel** : dimensions multiples simultanées
4. **La vitesse est maximale** : limite physique c
5. **L'énergie est minimale** : propagation passive

Ces propriétés font de la lumière le **médium computationnel idéal** pour :
- L'intelligence artificielle
- Le calcul tensoriel
- Les opérations massivement parallèles
- Les systèmes à faible consommation

Dans la section suivante, nous explorerons comment cette capacité computationnelle peut devenir un véritable raisonnement.

