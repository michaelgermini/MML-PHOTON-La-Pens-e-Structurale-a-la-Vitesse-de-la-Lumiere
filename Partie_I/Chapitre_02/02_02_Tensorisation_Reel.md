# 2.2 — Tensorisation du réel

## Introduction

Tensoriser, c'est projeter la complexité dans une structure ordonnée. Cette section explore comment le réel lui-même est naturellement tensoriel, et comment cette tensorisation permet de comprendre et manipuler le monde.

## Vision : images et vidéos

### Image statique

Une image RGB est naturellement un tenseur 3D :
```
Image[hauteur, largeur, 3]
```

Où les 3 canaux représentent Rouge, Vert, Bleu.

**Exemple** : Image 1920×1080
- Dimensions : [1080, 1920, 3]
- Éléments : 6 220 800 valeurs
- Structure : spatiale (2D) × couleur (1D)

### Vidéo

Une vidéo ajoute la dimension temporelle :
```
Video[hauteur, largeur, couleurs, temps]
```

**Exemple** : Vidéo 1920×1080, 30 fps, 1 seconde
- Dimensions : [1080, 1920, 3, 30]
- Éléments : 186 624 000 valeurs
- Structure : spatiale (2D) × couleur (1D) × temps (1D)

### La lumière comme tenseur

La lumière elle-même forme une scène tensorielle :
- **Position spatiale** : (x, y, z)
- **Direction** : (θ, φ)
- **Couleur** : λ (longueur d'onde)
- **Intensité** : I
- **Phase** : ϕ

```
Lumière[x, y, z, θ, φ, λ, I, ϕ]
```

Un tenseur d'ordre 8 !

## Langage : texte et parole

### Texte comme séquence

Un texte est représenté comme :
```
Texte[longueur_séquence, dimension_embedding]
```

**Exemple** : Phrase de 10 mots, embedding de 512 dimensions
- Dimensions : [10, 512]
- Structure : séquence (1D) × sémantique (1D)

### Embedding de mots

Chaque mot devient un vecteur dans un espace conceptuel :
```
Mot → Vecteur[512]
```

Les mots similaires sont proches dans cet espace.

### Interaction entre mots

Chaque interaction entre mots est un produit tensoriel :
```
Attention(Q[seq, dim], K[seq, dim], V[seq, dim])
```

Le produit QKᵀ crée une matrice d'interactions :
```
Interaction[i, j] = Similarité(mot_i, mot_j)
```

### Parole

Le signal audio est tensoriel :
```
Audio[temps, fréquences, canaux]
```

- **Temps** : échantillons temporels
- **Fréquences** : transformée de Fourier
- **Canaux** : stéréo (2) ou multi-microphones

## Cognition biologique

### Réseau neuronal

Un réseau neuronal biologique est un hyper-graphe :
```
Réseau[neurones, connexions, intensité, temporalité]
```

- **Neurones** : nœuds du réseau
- **Connexions** : synapses
- **Intensité** : force des connexions
- **Temporalité** : dynamique temporelle

### Activité cérébrale

Le cerveau produit en permanence des tenseurs d'activité :
```
Activité[positions_spatiales, temps, fréquences]
```

Mesurée par :
- **EEG** : électroencéphalographie
- **fMRI** : imagerie par résonance magnétique fonctionnelle
- **MEG** : magnétoencéphalographie

### Mémoire

La mémoire est tensorielle :
```
Mémoire[concepts, associations, contexte, temps]
```

- **Concepts** : éléments mémorisés
- **Associations** : liens entre concepts
- **Contexte** : situation de mémorisation
- **Temps** : moment de mémorisation

## Physique fondamentale

### Champs quantiques

Les champs quantiques sont décrits par des tenseurs :
```
Champ[position, temps, spin, charge]
```

### Relativité générale

La relativité générale repose sur un tenseur métrique :
```
g_μν[x, y, z, t]
```

Qui décrit la courbure de l'espace-temps.

### Mécanique des milieux continus

Les contraintes sont décrites par des tenseurs :
```
σ_ij[x, y, z, t]
```

Tenseur de contraintes dans un matériau.

## Données scientifiques

### Climatologie

Les données climatiques sont tensorielles :
```
Climat[latitude, longitude, altitude, temps, variables]
```

Variables : température, pression, humidité, etc.

### Astronomie

Les observations astronomiques :
```
Observation[position_angulaire, temps, longueur_onde, polarisation]
```

### Génétique

Les séquences génétiques :
```
Génome[positions, nucléotides, individus, temps]
```

## Structures sociales

### Réseaux sociaux

Un réseau social est tensoriel :
```
Réseau[utilisateurs, utilisateurs, temps, interactions]
```

- **Utilisateurs × Utilisateurs** : matrice d'adjacence
- **Temps** : évolution temporelle
- **Interactions** : types d'interactions

### Économie

Les données économiques :
```
Économie[pays, secteurs, temps, indicateurs]
```

## Avantages de la tensorisation

### Compression

Les tenseurs permettent :
- **Représentation compacte** : structure multidimensionnelle
- **Compression efficace** : corrélations entre dimensions
- **Réduction de dimensions** : PCA, auto-encodeurs

### Analyse

Les tenseurs permettent :
- **Décomposition** : SVD, CP, Tucker
- **Clustering** : regroupement multidimensionnel
- **Visualisation** : projections multidimensionnelles

### Manipulation

Les tenseurs permettent :
- **Transformations** : rotations, translations
- **Filtrage** : convolution multidimensionnelle
- **Interpolation** : valeurs intermédiaires

## Tensorisation optique

### Encodage photonique

En photonique, un tenseur peut être encodé comme :
```
Tenseur[lanes_spatiales, longueurs_onde, phases, temps]
```

- **Lanes spatiales** : guides d'onde parallèles
- **Longueurs d'onde** : multiplexage spectral
- **Phases** : modulations de phase
- **Temps** : modulations temporelles

### Exemple : tenseur 4×4×4

```
T[i, j, k] → Optique[4 lanes, 4 λ, 4 phases]
```

Toutes les dimensions sont **simultanées**.

### Avantage

- **Pas de séquence** : toutes les dimensions en parallèle
- **Pas de mémoire** : propagation directe
- **Pas de latence** : calcul instantané

## Synthèse

Le réel est naturellement tensoriel :
- **Vision** : images, vidéos (spatial × couleur × temps)
- **Langage** : texte, parole (séquence × sémantique × temps)
- **Cognition** : réseaux neuronaux (neurones × connexions × temps)
- **Physique** : champs, espace-temps (spatial × temporel × autres)

La tensorisation permet :
- **Compréhension** : structure du réel
- **Manipulation** : transformations efficaces
- **Calcul** : opérations parallèles

La photonique est idéale pour les tenseurs parce que :
- **Parallélisme naturel** : toutes les dimensions simultanées
- **Correspondance directe** : structure optique = structure tensorielle
- **Efficacité maximale** : propagation passive

Dans la section suivante, nous explorerons comment la contraction tensorielle est au cœur du sens.

