# 3.4 — Propagation = Exécution

## Introduction

C'est l'équation fondamentale du calcul photonique : **la propagation est le calcul**.

Si l'on exprime une opération comme une topologie de guides d'onde, alors chaque interférence est une multiplication, chaque chemin est une somme pondérée, chaque déphasage est une transformation.

Le calcul n'est plus un programme. Le calcul devient un espace. Et cet espace devient une pensée.

## Principe fondamental

### Équation de base

```
Propagation = Exécution
```

En d'autres termes :
- La lumière qui se propage **exécute** le calcul
- Pas besoin d'instructions
- Pas besoin d'horloge
- Seulement propagation

### Mécanisme

1. **Encodage** : données dans intensités/phases
2. **Propagation** : lumière traverse la structure
3. **Interférences** : réalisent les opérations
4. **Mesure** : résultats en sortie

## Exemples concrets

### Multiplication matricielle

**Opération :**
```
Y = W · X
```

**Réalisation optique :**
```
X (intensités) ──▶ MZI Mesh (phases W) ──▶ Y (intensités)
```

**Propagation :**
- La lumière entre avec intensités X
- Traverse le mesh avec phases W
- Sort avec intensités Y

**Temps :** ~100 ps (propagation uniquement)

### Convolution

**Opération :**
```
Y = X * K
```

**Réalisation optique :**
```
X (signal spatial) ──▶ Masque K ──▶ Y (signal résultant)
```

**Propagation :**
- La lumière se diffracte sur le masque
- La diffraction réalise la convolution
- Le résultat apparaît instantanément

**Temps :** ~10 ps (diffraction uniquement)

### Attention

**Opération :**
```
Attention(Q,K,V) = softmax(QKᵀ) V
```

**Réalisation optique :**
```
Q ──┐
    ├──▶ Interférence croisée ──▶ softmax ──▶ V ──▶ Output
K ──┘
```

**Propagation :**
- Q et K interfèrent (produit QKᵀ)
- Softmax normalise (optique ou électronique)
- V pondère le résultat

**Temps :** ~200 ps (propagation + interférence)

## Avantages de propagation = exécution

### Vitesse

- **Latence minimale** : seulement temps de propagation
- **Pas d'horloge** : pas de limite de fréquence
- **Vitesse maximale** : limitée seulement par c

### Efficacité

- **Pas d'énergie de calcul** : propagation passive
- **Seulement lasers + détection** : quelques milliwatts
- **Efficacité maximale** : 100-1000 TOPS/W

### Simplicité

- **Pas de programme** : structure = fonction
- **Pas de synchronisation** : propagation naturelle
- **Pas de gestion d'état** : propagation continue

## Limitations

### Structure fixe

- **Une fois fabriquée** : structure est fixe
- **Reconfiguration lente** : millisecondes
- **Flexibilité limitée** : matrices pré-programmées

### Précision

- **Analogique** : précision limitée par bruit
- **Typiquement** : 8-16 bits
- **Comparé à** : 32-64 bits en numérique

### Non-linéarités

- **Linéaires faciles** : multiplications, additions
- **Non-linéaires difficiles** : activations, softmax
- **Solution** : architectures hybrides

## Propagation comme raisonnement

### Raisonnement linéaire

```
Prémisse ──▶ Propagation ──▶ Conclusion
```

La propagation réalise l'inférence.

### Raisonnement parallèle

```
Prémisse 1 ──┐
Prémisse 2 ──┼──▶ Propagation ──▶ Conclusion
Prémisse 3 ──┘
```

Toutes les prémisses simultanées.

### Raisonnement conditionnel

```
Condition ──▶ Propagation conditionnelle ──▶ Conclusion
```

La structure route selon la condition.

## Espace comme calcul

### Principe

L'espace optique **devient** le calcul :
- Chaque région = fonction
- Chaque chemin = opération
- Chaque interférence = transformation

### Géométrisation

Le calcul devient une **question géométrique** :
- Comment structurer l'espace ?
- Comment organiser les chemins ?
- Comment créer les interférences ?

### Visualisation

On peut **voir** le calcul :
- Structure optique = calcul
- Propagation = exécution
- Interférences = opérations

## Synthèse

Propagation = Exécution représente :
1. **Un nouveau paradigme** : espace au lieu de temps
2. **Une efficacité maximale** : propagation passive
3. **Une vitesse maximale** : limitée seulement par c
4. **Une vision unifiée** : calcul, espace, pensée

La photonique réalise naturellement ce principe par propagation instantanée.

## Conclusion du Chapitre 3

Nous avons vu comment :
- Le calcul peut être une forme (structure)
- Les relations peuvent être des opérations
- La séquence peut être refusée (parallélisme total)
- La propagation peut être l'exécution

Ces principes fondamentaux ouvrent la voie au MML comme langage structurel pour la photonique.

Dans la Partie II, nous explorerons le MML en détail.

