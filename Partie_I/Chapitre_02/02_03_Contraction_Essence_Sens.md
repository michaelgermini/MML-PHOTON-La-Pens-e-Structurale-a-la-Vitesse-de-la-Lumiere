# 2.3 — La contraction comme essence du sens

## Introduction

Une contraction tensorielle est une réduction intelligente. On supprime des dimensions inutiles pour extraire une signification. C'est exactement ce que fait un être humain : un paysage est réduit → un souvenir, une phrase est réduite → une idée, un raisonnement est réduit → une conclusion.

## Définition mathématique

### Contraction simple

Une contraction tensorielle combine deux tenseurs en sommant sur des indices communs :

```
C[i, j] = Σₖ A[i, k] · B[k, j]
```

C'est la **multiplication matricielle** classique.

### Contraction générale

Pour des tenseurs d'ordre supérieur :

```
C[i₁, ..., iₘ, j₁, ..., jₙ] = Σₖ A[i₁, ..., iₘ, k] · B[k, j₁, ..., jₙ]
```

On somme sur l'index k commun.

### Notation d'Einstein

En notation d'Einstein (somme implicite) :

```
Cᵢⱼ = Aᵢₖ Bₖⱼ
```

Plus compact et élégant.

## Contraction comme réduction de sens

### Principe cognitif

La contraction réalise :
- **Réduction de dimensions** : moins de dimensions
- **Extraction de sens** : information essentielle
- **Synthèse** : combinaison intelligente

### Exemple : reconnaissance d'image

```
Image[1080, 1920, 3] → Features[64, 64, 256] → Classification[1000]
```

Chaque étape est une contraction qui réduit les dimensions tout en préservant l'information essentielle.

### Exemple : traitement de texte

```
Mots[100, 512] → Attention → Résumé[50, 512] → Classification[10]
```

La contraction extrait le sens essentiel.

## Contraction dans les Transformers

### Mécanisme d'attention

L'attention dans les Transformers :

```
Attention(Q, K, V) = softmax(QKᵀ / √d) V
```

Est fondamentalement une contraction :
1. **QKᵀ** : contraction sur la dimension d'embedding
2. **softmax** : normalisation
3. **·V** : contraction finale

### Produit QKᵀ

```
Scores[i, j] = Σₖ Q[i, k] · K[j, k]
```

Contraction sur la dimension d'embedding k.

### Pondération par V

```
Output[i, k] = Σⱼ Scores[i, j] · V[j, k]
```

Contraction sur la dimension de séquence j.

## Contraction optique

### Réalisation photonique

Une contraction peut être réalisée optiquement par :
1. **Encodage** : tenseurs dans lanes × λ
2. **Interférence** : multiplication par interférence
3. **Sommation** : accumulation optique
4. **Mesure** : détection de l'intensité résultante

### Exemple : multiplication matricielle

```
Y[i] = Σⱼ W[i, j] · X[j]
```

Réalisation optique :
- **X[j]** : intensités dans lanes j
- **W[i, j]** : phases dans MZI mesh
- **Y[i]** : intensités résultantes en lanes i

### Avantage : parallélisme total

Toutes les contractions se font **simultanément** :
- Pas de boucle sur j
- Pas de séquence
- Propagation unique = calcul complet

## Contraction comme acte cognitif

### Association

Une contraction associe :
- Deux concepts (tenseurs)
- En un nouveau concept (tenseur résultant)
- Par combinaison pondérée

### Abstraction

Une contraction abstrait :
- Détails → essence
- Particulier → général
- Complexe → simple

### Synthèse

Une contraction synthétise :
- Plusieurs sources → une conclusion
- Plusieurs perspectives → une vue unifiée
- Plusieurs idées → une idée nouvelle

## Exemples concrets

### Vision : de pixels à concepts

```
Pixels → Edges → Shapes → Objects → Scene
```

Chaque étape est une contraction qui extrait un niveau d'abstraction supérieur.

### Langage : de mots à sens

```
Mots → Phrases → Paragraphes → Document → Résumé
```

Chaque étape est une contraction qui synthétise le sens.

### Mémoire : de détails à souvenir

```
Expérience détaillée → Événements clés → Souvenir essentiel
```

La contraction extrait l'essence mémorable.

## Contraction et interférence

### Correspondance optique

Une contraction correspond à une **interférence** :
- **Tenseurs** : ondes lumineuses
- **Contraction** : interférence
- **Résultat** : intensité résultante

### Interprétation

L'interférence réalise naturellement :
- **Combinaison** : addition d'ondes
- **Pondération** : amplitudes différentes
- **Synthèse** : onde résultante

## Synthèse

La contraction tensorielle est :
1. **Mathématiquement** : réduction de dimensions
2. **Cognitivement** : extraction de sens
3. **Optiquement** : interférence d'ondes

C'est l'essence du sens : réduire la complexité pour extraire l'essentiel.

La photonique réalise naturellement les contractions par interférence, permettant un calcul cognitif instantané.

Dans la section suivante, nous explorerons comment lumière et tenseurs s'unissent dans la structure.

