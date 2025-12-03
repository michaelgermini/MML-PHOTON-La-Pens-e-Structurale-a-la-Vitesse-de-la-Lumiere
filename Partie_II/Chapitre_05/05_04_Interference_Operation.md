# 5.4 — L'Interférence comme Opération (->, <->, ::)

## Introduction

C'est le point le plus important de tout ce chapitre. Dans la photonique, l'interférence réalise naturellement des opérations mathématiques : interférence constructive = addition pondérée, interférence destructive = soustraction, couplage = mélange linéaire.

Dans le MML, les relations jouent exactement ce rôle.

## Correspondance fondamentale

### Relation `->` : Propagation unidirectionnelle

```mml
A -> B
```

**Sémantique MML :**
- "A donne B"
- "A se transmet à B"
- "A influence B"

**Photonique :**
- Guide d'onde simple
- Propagation directe
- Transmission d'intensité

**Opération mathématique :**
```
B = T · A
```

Où T est la transmission (typiquement ≈ 1).

### Relation `<->` : Transformation réciproque

```mml
A <-> B
```

**Sémantique MML :**
- Interaction
- Résonance
- Échange

**Photonique :**
- Interférence bidirectionnelle
- Coupleur symétrique
- MZI (Mach-Zehnder Interferometer)

**Opération mathématique :**
```
[B₁]   [U₁₁  U₁₂] [A₁]
[B₂] = [U₂₁  U₂₂] [A₂]
```

Où U est une matrice unitaire.

### Relation `::` : Couplage parallèle

```mml
A :: B
```

**Sémantique MML :**
- A et B partagent une zone de mélange
- Couplage parallèle
- Coexistence

**Photonique :**
- Mach-Zehnder Interferometer (MZI)
- Directional coupler
- Zone de mélange

**Opération mathématique :**
```
[B₁]   [cos(θ)  -sin(θ)] [A₁]
[B₂] = [sin(θ)   cos(θ)] [A₂]
```

Où θ contrôle le couplage.

## Interférence comme calcul

### Interférence constructive

Lorsque deux ondes sont en phase (ϕ = 0) :

```mml
A <-> B(0)
```

**Résultat :**
```
I_total = |A + B|² = A² + B² + 2AB > A² + B²
```

**Interprétation :**
- Addition renforcée
- Synergie
- Renforcement mutuel

### Interférence destructive

Lorsque deux ondes sont en opposition (ϕ = π) :

```mml
A <-> B(π)
```

**Résultat :**
```
I_total = |A - B|² = A² + B² - 2AB < A² + B²
```

**Interprétation :**
- Soustraction
- Annulation partielle
- Contraste

### Interférence partielle

Lorsque deux ondes sont déphasées (ϕ = π/2) :

```mml
A <-> B(π/2)
```

**Résultat :**
```
I_total = |A + iB|² = A² + B²
```

**Interprétation :**
- Addition simple
- Pas de renforcement
- Indépendance

## Opérations par interférence

### Addition

```mml
A -> C
B -> C
```

**Réalisation optique :**
- Deux chemins convergent
- Sommation d'intensités
- Addition optique

**Opération :**
```
C = A + B
```

### Soustraction

```mml
A -> C
B(π) -> C
```

**Réalisation optique :**
- B inversé par phase π
- Convergence avec inversion
- Soustraction optique

**Opération :**
```
C = A - B
```

### Multiplication

```mml
A <-> B
```

**Réalisation optique :**
- Interférence contrôlée
- Produit d'amplitudes
- Multiplication optique

**Opération :**
```
C = A · B · cos(Δϕ)
```

### Division

La division nécessite une architecture plus complexe avec rétroaction.

## Matrices par interférences

### Matrice 2×2

```mml
[[A B]]
   <-> [[C D]]
```

**Réalisation optique :**
- MZI mesh 2×2
- Matrice unitaire
- Transformation 2D

**Opération :**
```
[C]   [U₁₁  U₁₂] [A]
[D] = [U₂₁  U₂₂] [B]
```

### Matrice N×N

```mml
[[X₁ X₂ ... Xₙ]]
   <-> {Mesh}
   [[Y₁ Y₂ ... Yₙ]]
```

**Réalisation optique :**
- MZI mesh N×N
- Matrice unitaire N×N
- Transformation ND

## Attention par interférence

### Mécanisme

```mml
{Attention}
   [[Q%λ1 Q%λ2]]
      <-> [[K%λ1 K%λ2]]
         -> {Softmax}
            -> [[V%λ1 V%λ2]]
```

**Réalisation optique :**
1. **QKᵀ** : interférence croisée entre Q et K
2. **Softmax** : normalisation (optique ou électronique)
3. **·V** : pondération finale par V

**Opération :**
```
Attention = softmax(QKᵀ) · V
```

## Contraction tensorielle

### Principe

Une contraction tensorielle peut être réalisée par interférences :

```mml
[[A%λ1 A%λ2]]
   <-> [[B%λ1 B%λ2]]
      -> [[C]]
```

**Réalisation optique :**
- Interférence entre tenseurs
- Sommation sur dimensions communes
- Contraction optique

## Synthèse

Les relations MML correspondent aux opérations optiques :

| Relation MML | Opération Optique | Opération Mathématique |
|-------------|------------------|----------------------|
| `->` | Transmission | B = T·A |
| `<->` | Interférence | B = U·A (unitaire) |
| `::` | Couplage | B = C·A (couplage) |
| `->` avec phase | Modulation | B = e^(iϕ)·A |

**Correspondance :**
- Relation = opération
- Interférence = calcul
- Structure = fonction

**Avantages :**
- Calcul naturel par interférence
- Pas d'instructions nécessaires
- Opérations simultanées

Dans la section suivante, nous explorerons la compilation complète structure MML → structure optique.

