# 3.2 — Les relations comme opérations

## Introduction

Le MML repose sur une idée simple : **une relation est une opération**.

`->` n'est pas un symbole : c'est une transformation. `::` n'est pas une séparation : c'est un couplage. `[[ ]]` n'est pas une notation : c'est un tenseur.

## Relations MML fondamentales

### Propagation unidirectionnelle : `->`

**Sémantique :**
- A donne B
- A se transmet à B
- A influence B

**Réalisation optique :**
- Guide d'onde simple
- Propagation directe
- Transmission d'intensité

**Opération mathématique :**
```
B = T · A
```

Où T est la transmission (typiquement ≈ 1).

### Propagation bidirectionnelle : `<->`

**Sémantique :**
- Interaction réciproque
- Résonance
- Échange

**Réalisation optique :**
- Interférence bidirectionnelle
- Coupleur symétrique
- MZI (Mach-Zehnder Interferometer)

**Opération mathématique :**
```
[B₁]   [U₁₁  U₁₂] [A₁]
[B₂] = [U₂₁  U₂₂] [A₂]
```

Où U est une matrice unitaire.

### Couplage parallèle : `::`

**Sémantique :**
- A et B partagent une zone
- Mélange
- Couplage

**Réalisation optique :**
- Directional coupler
- Beam splitter
- Zone de mélange

**Opération mathématique :**
```
[B₁]   [cos(θ)  -sin(θ)] [A₁]
[B₂] = [sin(θ)   cos(θ)] [A₂]
```

Où θ contrôle le couplage.

### Flux dominant : `=>>`

**Sémantique :**
- Flux préférentiel
- Propagation accélérée
- Direction forte

**Réalisation optique :**
- Amplification optique
- Chemin privilégié
- Couplage asymétrique

**Opération mathématique :**
```
B = G · A
```

Où G > 1 est le gain.

## Relations complexes

### Séquence de relations

```mml
A -> B -> C
```

Réalisation optique :
```
A ──▶ Guide ──▶ B ──▶ Guide ──▶ C
```

Opération mathématique :
```
C = T₂ · T₁ · A
```

### Relations parallèles

```mml
A -> B₁
A -> B₂
A -> B₃
```

Réalisation optique :
```
A ──▶ Splitter ──▶ B₁
    └─▶ B₂
    └─▶ B₃
```

Opération mathématique :
```
B₁ = T₁ · A
B₂ = T₂ · A
B₃ = T₃ · A
```

### Relations croisées

```mml
A <-> B
B <-> C
```

Réalisation optique :
```
A ←→ MZI₁ ←→ B ←→ MZI₂ ←→ C
```

Opération mathématique :
```
C = U₂ · U₁ · A
```

## Relations et phases

### Phase comme nuance

```mml
A(π/2) -> B
```

Réalisation optique :
- Phase shifter avec déphasage π/2
- Rotation de +90°

Opération mathématique :
```
B = e^(iπ/2) · A = i · A
```

### Phase comme signe

```mml
A(π) -> B
```

Réalisation optique :
- Phase shifter avec déphasage π
- Inversion complète

Opération mathématique :
```
B = e^(iπ) · A = -A
```

### Phase comme pondération

```mml
A(ϕ) -> B
```

Réalisation optique :
- Phase shifter avec déphasage ϕ
- Pondération complexe

Opération mathématique :
```
B = e^(iϕ) · A
```

## Relations et tenseurs

### Blocs comme tenseurs

```mml
[[A B C]]
```

Réalisation optique :
- 3 lanes parallèles
- Tenseur d'ordre 1 (vecteur)

### Relations entre tenseurs

```mml
[[A B]] -> [[C D]]
```

Réalisation optique :
- 2×2 mesh optique
- Multiplication matricielle

Opération mathématique :
```
[C]   [M₁₁  M₁₂] [A]
[D] = [M₂₁  M₂₂] [B]
```

### Relations multidimensionnelles

```mml
[[A%λ1 A%λ2]] -> [[B%λ1 B%λ2]]
```

Réalisation optique :
- 2 lanes × 2 longueurs d'onde
- Tenseur 2×2

Opération mathématique :
```
B[i, j] = Σₖ M[i, k, j] · A[k, j]
```

## Relations et régions

### Régions fonctionnelles

```mml
{Region}
   [[A]]
      -> [[B]]
```

Réalisation optique :
- Sous-réseau optique délimité
- Fonction spécifique

### Régions imbriquées

```mml
{Outer}
   {Inner}
      [[A]]
         -> [[B]]
```

Réalisation optique :
- Hiérarchie de sous-réseaux
- Organisation modulaire

## Compilation des relations

### Étape 1 : Parsing

Parser les relations MML en graphe :
- Nœuds : blocs
- Arêtes : relations
- Attributs : phases, régions

### Étape 2 : Mapping

Mapper le graphe sur topologie optique :
- Nœuds → guides d'onde
- Arêtes → composants optiques
- Attributs → paramètres

### Étape 3 : Optimisation

Optimiser la topologie :
- Minimiser les croisements
- Équilibrer les longueurs
- Réduire les pertes

## Synthèse

Les relations MML sont :
1. **Des opérations** : pas seulement des symboles
2. **Des transformations** : changent les états
3. **Des structures** : définissent la topologie
4. **Des fonctions** : réalisent des calculs

En photonique :
- Relations → composants optiques
- Structure → fonction
- Propagation → exécution

Dans la section suivante, nous explorerons le refus de la séquence.

