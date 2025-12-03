# 7.1 — Les guides d'onde : les routes de la lumière

## Introduction

Un guide d'onde est l'équivalent optique d'un fil électrique, mais infiniment plus subtil. Il confine la lumière et la dirige où nous le souhaitons.

## Principe de confinement

### Indice de réfraction

La lumière est confinée grâce à la différence d'indice :
- **n₁** : cœur du guide (silicium, n ≈ 3.5)
- **n₂** : cladding (dioxyde de silicium, n ≈ 1.5)

Si **n₁ > n₂**, la lumière est piégée et avance.

### Condition de guidage

Pour qu'un mode soit guidé :
```
n₁ > n_eff > n₂
```

Où n_eff est l'indice effectif du mode.

## Modes optiques

### Mode fondamental

Le mode fondamental **TE₀** est celui utilisé par les puces de calcul :
- **Stable** : résistant aux perturbations
- **Efficace** : faible perte
- **Prévisible** : comportement connu

### Modes d'ordre supérieur

Les modes d'ordre supérieur (TE₁, TE₂, ...) :
- **Moins stables** : sensibles aux perturbations
- **Plus de pertes** : dispersion modale
- **Évités** : dans les puces de calcul

## Capacité de transport

### Dimensions multiples

Un guide d'onde peut transporter :
- **Plusieurs longueurs d'onde** simultanément (WDM)
- **Plusieurs phases** (modulation)
- **Plusieurs intensités** (modulation d'amplitude)

### Vecteur complexe

Un guide d'onde = un **vecteur complexe** transporté physiquement :
- **Amplitude** : intensité lumineuse
- **Phase** : déphasage
- **Longueur d'onde** : couleur

## Types de guides

### Guide rectangulaire

**Structure :**
- Section rectangulaire
- Cœur : silicium
- Cladding : SiO₂

**Avantages :**
- Fabrication simple
- Intégration facile
- Compatible CMOS

### Guide rib

**Structure :**
- Rib (côte) sur substrat
- Confinement partiel
- Plus large

**Avantages :**
- Moins de pertes
- Plus facile à coupler
- Tolérance fabrication

### Guide strip

**Structure :**
- Strip complet
- Confinement total
- Plus étroit

**Avantages :**
- Confinement maximal
- Plus compact
- Densité élevée

## Pertes dans les guides

### Types de pertes

1. **Pertes de propagation** : absorption, diffusion
2. **Pertes de courbure** : rayon de courbure trop petit
3. **Pertes de couplage** : mauvaise connexion
4. **Pertes de surface** : rugosité

### Valeurs typiques

- **Silicium** : 1-3 dB/cm
- **Nitrate de silicium** : 0.1 dB/cm
- **Verre** : 0.01 dB/cm

### Minimisation

- **Matériaux à faible perte** : Si₃N₄
- **Rayons de courbure larges** : > 5 μm
- **Surfaces polies** : rugosité < 1 nm

## Correspondance MML

### Bloc → Guide d'onde

```mml
[[A]]
```

**Correspondance :**
- 1 élément = 1 guide d'onde
- Bloc simple = lane unique

### Bloc multiple → Guides parallèles

```mml
[[A B C]]
```

**Correspondance :**
- 3 éléments = 3 guides parallèles
- Bloc multiple = lanes parallèles

## Applications

### Routage optique

```mml
A -> B
A -> C
```

**Réalisation :**
- Guide d'onde avec splitter
- Distribution d'énergie
- Routage spatial

### Réseaux complexes

```mml
[[A B]]
   -> {Mesh}
   [[C D]]
```

**Réalisation :**
- Réseau de guides d'onde
- MZI mesh
- Transformation optique

## Synthèse

Les guides d'onde sont les **routes de la lumière** :

| Aspect | Rôle |
|--------|------|
| **Confinement** | Piéger la lumière |
| **Direction** | Guider la propagation |
| **Transport** | Multiples dimensions |
| **Routage** | Distribuer l'énergie |

**Correspondance MML :**
- Bloc `[[A]]` ↔ 1 guide d'onde
- Bloc `[[A B]]` ↔ 2 guides parallèles
- Relation `->` ↔ connexion de guides

Dans la section suivante, nous explorerons les modulateurs.



