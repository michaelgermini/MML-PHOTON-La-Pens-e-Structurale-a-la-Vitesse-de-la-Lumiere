# 1.2 — La lumière : vitesse, phase, interférence

## Introduction : les propriétés fondamentales de la lumière

Contrairement à l'électron, la lumière n'a pas de masse. Elle ne se heurte pas à la matière de la même manière. Elle glisse, elle interfère, elle propulse le sens au rythme le plus rapide possible : **la vitesse de la lumière**.

Mais la vraie magie réside ailleurs : dans les propriétés qui font de la lumière un médium computationnel naturel.

## La vitesse de la lumière : limite physique absolue

### Vitesse dans le vide : c = 299 792 458 m/s

La vitesse de la lumière dans le vide est une constante universelle, la même pour tous les observateurs (relativité restreinte). C'est la vitesse maximale à laquelle toute information peut se propager.

### Vitesse dans la matière : c/n

Dans un matériau d'indice de réfraction n, la lumière se propage à :
```
v = c/n
```

Exemples :
- **Air** : n ≈ 1,0003 → v ≈ c
- **Verre** : n ≈ 1,5 → v ≈ 0,67c
- **Silicium** : n ≈ 3,5 → v ≈ 0,29c
- **Nitrate de silicium (Si₃N₄)** : n ≈ 2,0 → v ≈ 0,5c

Même ralentie, la lumière reste **des milliers de fois plus rapide** que les signaux électroniques.

### Latence optique

Sur une puce photonique typique :
- **Longueur de guide** : ~1 cm
- **Vitesse effective** : ~0,5c = 1,5×10⁸ m/s
- **Latence** : ~67 ps (picosecondes)

Comparé à un GPU :
- **Latence mémoire** : ~100 ns (nanosecondes)
- **Latence optique** : **1500 fois plus rapide**

## L'amplitude : transporter l'information

### Intensité lumineuse

L'amplitude d'une onde lumineuse détermine son intensité :
```
I = |E|²
```

Où E est le champ électrique de l'onde.

### Encodage d'information

On peut encoder des valeurs numériques dans l'intensité :
- **Valeur 0** → intensité nulle
- **Valeur 1** → intensité maximale
- **Valeurs intermédiaires** → intensités proportionnelles

### Avantages

- **Analogique naturel** : valeurs continues possibles
- **Pas de quantification** : précision limitée seulement par le bruit
- **Mesure directe** : photodiodes mesurent directement l'intensité

## La phase : la dimension cachée

### Définition

La phase ϕ d'une onde décrit sa position dans son cycle :
```
E(t) = A·cos(ωt + ϕ)
```

Où :
- A : amplitude
- ω : fréquence angulaire
- ϕ : phase

### Propriétés cruciales

La phase permet de :
- **Encoder des valeurs complexes** : amplitude + phase = nombre complexe
- **Contrôler les interférences** : phase détermine si interférence constructive ou destructive
- **Représenter des signes** : phase π = inversion (valeur négative)

### Contrôle de phase

Les modulateurs de phase permettent de modifier ϕ :
- **Thermo-optique** : changement d'indice par température
- **Électro-optique** : effet Pockels/Kerr
- **Précision** : jusqu'à quelques milliradians

## L'interférence : le calcul naturel

### Principe de superposition

Lorsque deux ondes se rencontrent, elles s'additionnent :
```
E_total = E₁ + E₂
```

### Interférence constructive

Si les phases sont alignées (ϕ₁ ≈ ϕ₂) :
```
I_total = |E₁ + E₂|² = I₁ + I₂ + 2√(I₁I₂) > I₁ + I₂
```

L'intensité résultante est **supérieure** à la somme des intensités individuelles.

### Interférence destructive

Si les phases sont opposées (ϕ₁ ≈ ϕ₂ + π) :
```
I_total = |E₁ + E₂|² = I₁ + I₂ - 2√(I₁I₂) < I₁ + I₂
```

L'intensité résultante est **inférieure** à la somme.

### Interférence comme calcul

Une interférence réalise naturellement :
- **Addition pondérée** : I₁ + I₂ avec coefficient d'interférence
- **Soustraction** : si phases opposées
- **Multiplication complexe** : si on considère les amplitudes complexes

C'est le **calcul le plus primitif du monde** : deux ondes qui se rencontrent effectuent automatiquement une opération mathématique.

## La longueur d'onde : dimension supplémentaire

### Multiplexage spectral

Chaque longueur d'onde λ est indépendante :
- **λ₁ = 1310 nm** (infrarouge)
- **λ₂ = 1550 nm** (télécom)
- **λ₃ = 850 nm** (visible)

Ces ondes peuvent coexister dans le même guide sans interférer.

### Dimension tensorielle

Chaque longueur d'onde peut représenter une **dimension différente** d'un tenseur :
- **Lane spatiale 1, λ₁** → T[1,1]
- **Lane spatiale 1, λ₂** → T[1,2]
- **Lane spatiale 2, λ₁** → T[2,1]
- **Lane spatiale 2, λ₂** → T[2,2]

Un tenseur 2×2 peut être encodé dans 2 lanes × 2 longueurs d'onde.

### Parallélisme massif

Avec 64 longueurs d'onde et 64 lanes spatiales :
- **4096 dimensions** simultanées
- **Calcul parallèle** total
- **Pas de séquence** nécessaire

## La cohérence : stabilité computationnelle

### Cohérence temporelle

Pour que les interférences soient stables, les ondes doivent être **cohérentes** :
- **Même fréquence** : ω₁ = ω₂
- **Phase stable** : différence de phase constante
- **Source laser** : nécessaire pour cohérence

### Cohérence spatiale

Les ondes doivent aussi être cohérentes spatialement :
- **Même mode** : même distribution spatiale
- **Alignement** : guides d'onde bien alignés

### Importance pour le calcul

Sans cohérence :
- **Interférences instables** : résultats aléatoires
- **Bruit** : perte de précision
- **Calcul impossible** : résultats non reproductibles

Avec cohérence :
- **Interférences stables** : résultats reproductibles
- **Précision élevée** : jusqu'à 8-16 bits
- **Calcul fiable** : opérations déterministes

## Synthèse : la lumière comme médium computationnel

Les propriétés fondamentales de la lumière en font un médium computationnel naturel :

| Propriété | Rôle Computationnel |
|----------|-------------------|
| **Vitesse c** | Latence minimale |
| **Amplitude** | Encodage de valeurs |
| **Phase** | Nuance, signe, complexité |
| **Interférence** | Calcul automatique |
| **Longueur d'onde** | Dimension tensorielle |
| **Cohérence** | Stabilité computationnelle |

Ces propriétés ne sont pas de simples paramètres physiques : **ce sont des axes cognitifs potentiels**.

Dans la section suivante, nous verrons comment ces propriétés peuvent être exploitées pour créer un véritable système de calcul.

