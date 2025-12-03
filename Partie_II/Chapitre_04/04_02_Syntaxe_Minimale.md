# 4.2 — Syntaxe minimale

## Introduction

Le MML repose sur une idée essentielle : **moins il y a de symboles, plus la structure est pure**.

Voici les éléments fondamentaux qui constituent l'alphabet minimal du MML.

## Les blocs `[[...]]`

### Définition

Les blocs représentent :
- Des **tenseurs**
- Des **ensembles**
- Des **régions structurelles**
- Des **sous-univers**

### Syntaxe

```mml
[[A]]              # Bloc simple (tenseur d'ordre 1)
[[A B C]]          # Bloc multiple (tenseur d'ordre 1, 3 éléments)
[[A B]]            # Bloc de 2 éléments
[[U V W]]          # Bloc de 3 éléments
```

### Sémantique

Un bloc `[[A B C]]` signifie :
- Trois entités **parallèles**
- Trois **lanes spatiales** en photonique
- Trois **dimensions** d'un tenseur

## Les flux `->`, `<-`, `<->`

### Propagation unidirectionnelle : `->`

```mml
A -> B
```

Signifie :
- **A donne B**
- **A se transmet à B**
- **A influence B**

En photonique : guide d'onde simple, propagation directe.

### Propagation inverse : `<-`

```mml
A <- B
```

Signifie :
- **B donne A**
- Direction inverse de `->`

### Propagation bidirectionnelle : `<->`

```mml
A <-> B
```

Signifie :
- **Interaction réciproque**
- **Résonance**
- **Échange**

En photonique : interférence bidirectionnelle, coupleur symétrique.

## Les relations parallèles `::`

### Syntaxe

```mml
A :: B
```

Signifie :
- **A et B partagent une zone de mélange**
- **Couplage parallèle**
- **Relation simultanée**

En photonique : coupleur directionnel, beam splitter.

## Les régions `{ }`

### Syntaxe

```mml
{RegionName}
   [[A]]
      -> [[B]]
```

Signifie :
- **Zone fonctionnelle** ou **contextuelle**
- **Sous-réseau** délimité
- **MULS** (Mini-Univers Logico-Structurel)

### Exemples

```mml
{Attention}
   [[Q K]]
      <-> [[V]]

{Phase}
   [[A]]
      -> [[B]]

{Mesh}
   [[X]]
      -> [[Y]]
```

## Les phases `( )`

### Syntaxe

```mml
A(π/2)
A(π)
A(ϕ)
```

Signifie :
- **Nuance**
- **Rotation**
- **Décalage**

En photonique : phase shifter avec déphasage spécifié.

### Valeurs courantes

- `(0)` : pas de décalage
- `(π/2)` : rotation +90°
- `(π)` : inversion complète
- `(ϕ)` : phase variable

## Les spectres `%λ`

### Syntaxe

```mml
A%λ1
A%λ2
A%λ3
```

Signifie :
- **Dimension spectrale**
- **Longueur d'onde** spécifique
- **Canal WDM**

### Exemples

```mml
[[X%λ1 X%λ2 X%λ3]]    # 3 longueurs d'onde
[[A%λ1 B%λ1]]          # 2 lanes, même longueur d'onde
```

## Combinaisons

### Exemple simple

```mml
[[A B]]
   -> [[C D]]
```

Signifie :
- Bloc d'entrée : A, B
- Propagation vers bloc de sortie : C, D
- Opération : multiplication matricielle 2×2

### Exemple avec région

```mml
{Mesh}
   [[X%λ1 X%λ2]]
      -> [[Y%λ1 Y%λ2]]
```

Signifie :
- Région fonctionnelle : Mesh
- Entrée : 2 lanes × 2 longueurs d'onde
- Sortie : 2 lanes × 2 longueurs d'onde
- Opération : transformation tensorielle

### Exemple complexe

```mml
{Attention}
   [[Q%λ1 Q%λ2]]
      <-> [[K%λ1 K%λ2]]
         -> {Softmax}
            -> [[V%λ1 V%λ2]]
               -> [[Output%λ1 Output%λ2]]
```

Signifie :
- Mécanisme d'attention
- Q et K interfèrent (produit QKᵀ)
- Softmax normalise
- V pondère
- Sortie finale

## Règles de syntaxe

### Priorité

1. **Blocs** `[[ ]]` : groupent les éléments
2. **Phases** `( )` : s'appliquent aux éléments
3. **Spectres** `%λ` : spécifient les dimensions spectrales
4. **Relations** `->`, `<->`, `::` : lient les blocs
5. **Régions** `{ }` : délimitent les contextes

### Indentation

L'indentation structure la hiérarchie :

```mml
{Region}
   [[A]]
      -> [[B]]
         -> [[C]]
```

Chaque niveau d'indentation représente une étape de propagation.

## Avantages de la syntaxe minimale

### Simplicité

- **Peu de symboles** : facile à apprendre
- **Lisibilité** : structure claire
- **Expressivité** : beaucoup avec peu

### Correspondance naturelle

- **Blocs** ↔ lanes optiques
- **Flux** ↔ guides d'onde
- **Relations** ↔ interférences
- **Régions** ↔ sous-réseaux

### Compilation directe

La syntaxe MML se compile **directement** en topologie optique :
- Pas de transformation complexe
- Correspondance 1:1
- Compilation simple

## Synthèse

La syntaxe minimale du MML permet d'exprimer :
- **Structures complexes** avec peu de symboles
- **Relations topologiques** naturellement
- **Opérations tensorielles** directement
- **Architectures photoniques** intuitivement

Dans la section suivante, nous explorerons en détail les blocs, flux et relations.

