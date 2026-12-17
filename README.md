# Dimensio — labo des dimensions

Une app web ouverte pour **visualiser** comment un objet ou une matière se comporte selon le nombre de dimensions (0D → 4D), et pour **tester ses propres formules**.

Inspirée par la vidéo *« Les dimensions expliquées par un stickman »* (chaîne EGO), elle prolonge l'idée en outil interactif : chaque dimension en plus, c'est du sens en plus.

## Ce que ça fait

**Module Dimensions**
- 0D (le point invisible), 1D (la ligne et ce qu'on y perçoit), 2D (coupe d'une sphère qui traverse un plan)
- 3D (sphère / cube en fil de fer)
- 4D : **tesseract** avec rotations dans les plans XW / YW / ZW, et **bouteille de Klein**
- 4D **temps / univers bloc** : l'espace-temps empilé en « bloc », avec un plan du *présent* inclinable par la vitesse de l'observateur — visualise la **relativité de la simultanéité**
- un texte explicatif par dimension, avec les références (Euclide, Flatland, Kant, Minkowski…)

**Module Particules & formules**
- **Paquet d'onde quantique 1D** — équation de Schrödinger dépendante du temps, résolue par *split-step Fourier* (ħ = m = 1). Potentiel `V(x)` libre : harmonique, barrière (effet tunnel), puits…
- **Fentes de Young** — figure d'interférence `I(θ) = sinc²(πa·sinθ/λ)·cos²(πd·sinθ/λ)`, avec rendu couleur selon λ
- **Champ de Coulomb** — charges posées à la souris, lignes de champ en 1/r²
- **Trajectoire par formule** — `x(t)`, `y(t)`, `z(t)` via [math.js], projetée en 1D / 2D / 3D

## Technique

- Un seul fichier `index.html`, **sans build, sans dépendance lourde**.
- Rendu : `<canvas>` natif + algèbre nD maison (projection 4D → 3D → 2D).
- Parsing des formules : [math.js](https://mathjs.org) (CDN).
- FFT radix-2 maison pour le solveur de Schrödinger (roundtrip exact à ε machine, norme ∫|ψ|² conservée à 1,000).

## Lancer

Aucune installation : ouvre `index.html` dans un navigateur, ou sers le dossier :

```bash
python3 -m http.server 8000
# puis http://localhost:8000
```

## Pistes de prolongation

- Coupe 3D d'un objet 4D (généralise la coupe 2D déjà présente)
- Schrödinger 2D, puits multiples, états liés
- Cône de lumière et lignes d'univers accélérées dans l'univers bloc
- Export d'images / partage d'une config par URL

## Avertissement

Les modèles physiques sont simplifiés à visée **pédagogique** — pour comprendre et visualiser, pas pour du calcul de référence.

## Licence

MIT — voir [LICENSE](./LICENSE).
