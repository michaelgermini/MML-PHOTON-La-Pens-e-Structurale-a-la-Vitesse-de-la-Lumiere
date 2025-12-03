# 5.5 — Structure MML → structure optique : compilation immédiate

## Introduction

Voici un exemple complet qui montre comment une structure MML se compile directement en architecture optique, et comment la lumière exécute instantanément l'opération correspondante.

## Exemple complet

### Code MML

```mml
[[X%λ1 X%λ2]]
   -> {Mesh::Interf}
   [[Y%λ1 Y%λ2]]
```

### Interprétation

**Structure MML :**
- Bloc d'entrée : `[[X%λ1 X%λ2]]` (2 lanes spatiales × 2 lanes spectrales)
- Région fonctionnelle : `{Mesh::Interf}` (réseau d'interférences)
- Bloc de sortie : `[[Y%λ1 Y%λ2]]` (2 lanes spatiales × 2 lanes spectrales)

### Compilation optique

**Étape 1 : Parsing**
- Identifier les blocs : entrée et sortie
- Identifier les dimensions : 2 spatiales × 2 spectrales
- Identifier la région : Mesh avec interférences

**Étape 2 : Mapping spatial**
- 2 lanes d'entrée → 2 waveguides d'entrée
- 2 lanes de sortie → 2 waveguides de sortie
- Mesh → réseau MZI 2×2

**Étape 3 : Mapping spectral**
- %λ1 → longueur d'onde λ₁ (ex: 1310 nm)
- %λ2 → longueur d'onde λ₂ (ex: 1550 nm)
- WDM mux → combine les λ dans chaque waveguide
- WDM demux → sépare les λ en sortie

**Étape 4 : Génération topologie**

```
┌─────────┐     ┌──────────┐     ┌─────────┐
│ Laser λ₁│────▶│          │────▶│  PD λ₁  │
│ Laser λ₂│────▶│   MZI    │────▶│  PD λ₂  │
│         │     │   Mesh   │     │         │
│ Input X │     │   2×2    │     │Output Y │
└─────────┘     └──────────┘     └─────────┘
```

### Exécution optique

**Propagation :**
1. **Encodage** : X[λ₁, λ₂] encodé comme intensités dans 2 lanes
2. **WDM mux** : combine λ₁ et λ₂ dans chaque lane
3. **Propagation** : lumière traverse le MZI mesh
4. **Interférences** : réalisent la transformation matricielle
5. **WDM demux** : sépare λ₁ et λ₂ en sortie
6. **Mesure** : Y[λ₁, λ₂] mesuré comme intensités

**Temps :** ~100 ps (propagation uniquement)

## Algorithme de compilation

### Étape 1 : Parsing MML

```python
def parse_mml(code):
    # Parse la structure MML
    # Identifie blocs, relations, régions, phases, spectres
    return ast
```

### Étape 2 : Extraction des dimensions

```python
def extract_dimensions(ast):
    spatial_dims = count_spatial_lanes(ast)
    spectral_dims = count_spectral_lanes(ast)
    return (spatial_dims, spectral_dims)
```

### Étape 3 : Génération topologie

```python
def generate_topology(ast, dims):
    # Créer les waveguides
    waveguides = create_waveguides(dims.spatial)
    
    # Créer le mesh d'interférences
    mesh = create_mzi_mesh(dims.spatial)
    
    # Ajouter WDM mux/demux
    wdm = create_wdm(dims.spectral)
    
    return topology
```

### Étape 4 : Optimisation

```python
def optimize_topology(topology):
    # Minimiser les croisements
    # Équilibrer les longueurs
    # Réduire les pertes
    return optimized_topology
```

## Correspondances systématiques

### Blocs → Waveguides

| MML | Optique |
|-----|---------|
| `[[A]]` | 1 waveguide |
| `[[A B]]` | 2 waveguides parallèles |
| `[[A B C]]` | 3 waveguides parallèles |

### Relations → Composants

| MML | Optique |
|-----|---------|
| `->` | Guide d'onde |
| `<->` | MZI |
| `::` | Coupleur directionnel |

### Spectres → WDM

| MML | Optique |
|-----|---------|
| `%λ1` | Canal WDM 1 |
| `%λ2` | Canal WDM 2 |
| `%λ1 %λ2` | Multiplexage 2 canaux |

### Phases → Modulateurs

| MML | Optique |
|-----|---------|
| `(0)` | Pas de phase |
| `(π/2)` | Phase shifter +90° |
| `(π)` | Phase shifter +180° |

### Régions → Sous-réseaux

| MML | Optique |
|-----|---------|
| `{Mesh}` | Réseau MZI |
| `{Filter}` | Filtre optique |
| `{MULS}` | Sous-réseau délimité |

## Exemple : Attention photonique

### Code MML

```mml
{Attention}
   [[Q%λ1 Q%λ2]]
      <-> [[K%λ1 K%λ2]]
         -> {Softmax}
            -> [[V%λ1 V%λ2]]
               -> [[Output%λ1 Output%λ2]]
```

### Compilation optique

**Structure générée :**
1. **Q, K** : 2 lanes × 2 λ → encodeurs
2. **Interférence croisée** : MZI mesh pour QKᵀ
3. **Softmax** : normalisation (optique ou électronique)
4. **V** : pondération finale
5. **Output** : détecteurs pour résultat

**Topologie :**
```
Q ──┐
    ├──▶ Cross Interf ──▶ Softmax ──▶ V ──▶ Output
K ──┘      (QKᵀ)
```

## Avantages de la compilation directe

### Simplicité

- **Correspondance 1:1** : pas de transformation complexe
- **Compilation simple** : mapping direct
- **Compréhension facile** : structure MML = structure optique

### Efficacité

- **Pas d'overhead** : compilation minimale
- **Optimisation directe** : sur la structure
- **Exécution rapide** : propagation instantanée

### Expressivité

- **Structure complète** : MML exprime toute la topologie
- **Pas de perte** : toutes les informations préservées
- **Flexibilité** : structures complexes possibles

## Limitations

### Structure fixe

- **Une fois compilée** : topologie fixe
- **Recompilation nécessaire** : pour changer
- **Flexibilité limitée** : matrices pré-programmées

### Complexité

- **Structures complexes** : peuvent être difficiles à compiler
- **Optimisation** : peut être complexe
- **Validation** : nécessite simulation

## Synthèse

La compilation MML → Optique est :

1. **Directe** : correspondance 1:1
2. **Simple** : mapping systématique
3. **Efficace** : pas d'overhead
4. **Expressif** : structures complexes possibles

**Principe fondamental :**
```
Structure MML = Structure Optique = Fonction Computationnelle
```

Ce que vous écrivez en MML devient directement une architecture photonique qui exécute le calcul par propagation.

## Conclusion du Chapitre 5

Nous avons établi la correspondance complète MML ↔ Photonique :

- **Lanes spatiales** : blocs ↔ waveguides
- **Lanes spectrales** : %λ ↔ WDM
- **Phase** : (ϕ) ↔ phase shifter
- **Interférence** : relations ↔ opérations
- **Compilation** : structure MML → topologie optique

Le MML est le langage naturel de la photonique computationnelle.

Dans le Chapitre 6, nous explorerons le TULC appliqué à la lumière.

