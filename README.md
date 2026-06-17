# Mon Sénégal, Mon Avenir, restitution du Forum national

Site one-pager de restitution du **Forum national d'élaboration de messages stratégiques** pour lutter contre la migration irrégulière et promouvoir les opportunités locales au Sénégal.

**Dakar, 09 et 10 juin 2026, Hôtel Noom (ex-Radisson Blu).**
Programme Opérationnel Conjoint II (POC II), financé par l'Union européenne.

---

## Aperçu

Le site comprend **deux pages** :

- **`index.html`** : le rapport de restitution (page principale).
- **`album.html`** : un diaporama photo plein écran, accessible depuis le rapport.

Le rapport présente, sur une seule page :

1. Le Forum en bref (contexte, chiffres, parties prenantes, objectifs)
2. Le cadrage stratégique national posé par le CILMI (SNLMI, chiffres clés, territorialisation)
3. Le déroulé des deux journées
4. La méthodologie de travail (rotations croisées)
5. Les travaux des quatre groupes thématiques
6. La synthèse transversale (convergences, points d'arbitrage, orientations)
7. Les recommandations du Forum
8. La communication et la couverture médiatique (TV, presse, web, digital)

Un bandeau « Album photo » en bas du rapport (et un lien dans le menu) ouvre le diaporama.
L'album propose la navigation au clavier (flèches), au tactile (swipe), la lecture
automatique et un retour vers le rapport.

---

## Mise en ligne (GitHub Pages)

1. Créez un dépôt sur GitHub et poussez ces fichiers :
   ```bash
   git init
   git add .
   git commit -m "Restitution du Forum national, Mon Sénégal Mon Avenir"
   git branch -M main
   git remote add origin https://github.com/VOTRE-COMPTE/VOTRE-REPO.git
   git push -u origin main
   ```
2. Sur GitHub, allez dans **Settings → Pages**.
3. Sous **Source**, choisissez la branche `main` et le dossier `/ (root)`.
4. Le site sera publié sous quelques minutes à l'adresse
   `https://VOTRE-COMPTE.github.io/VOTRE-REPO/`.

Aucune dépendance, aucun build. Le site est en HTML, CSS et JavaScript statiques.

---

## Ajouter vos photos à l'album

Le diaporama (`album.html`) affiche pour l'instant des **emplacements réservés**.
Les remplacer par vos vraies photos est très simple, tout se passe au même endroit.

1. Déposez vos images dans le dossier `images/` (format paysage de préférence,
   noms sans espaces ni accents, par exemple `ouverture.jpg`).
2. Ouvrez `album.html`, repérez en haut du `<script>` la liste `PHOTOS`. Chaque ligne
   correspond à une photo :
   ```js
   { src:"", kicker:"Jour 1", title:"Cérémonie d'ouverture" },
   ```
3. Renseignez `src` avec le chemin de votre image :
   ```js
   { src:"images/ouverture.jpg", kicker:"Jour 1", title:"Cérémonie d'ouverture" },
   ```
4. Adaptez librement le `kicker` (Jour 1 / Jour 2) et le `title` (la légende).
   Vous pouvez ajouter ou retirer des lignes pour avoir plus ou moins de photos.

Les emplacements laissés avec `src:""` restent affichés en cadre réservé, sans gêner le reste.

Le guide complet est aussi dans [`images/README.md`](images/README.md).

### Visuel de couverture du rapport

La grande image du rapport est `assets/hero_left.jpg`. Pour la remplacer, déposez votre
image dans `assets/` et changez son nom dans `index.html` (ligne `hero-photo`).

---

## Structure du dépôt

```
.
├── index.html              Le rapport (page principale)
├── album.html              Le diaporama photo
├── assets/
│   ├── style.css           Feuille de style (identité POC II)
│   ├── data.json           Données du rapport (référence)
│   ├── hero_left.jpg       Visuel de couverture
│   └── logos_partenaires.png  Logos des partenaires
├── images/                 Vos photos du forum (à ajouter)
│   └── README.md           Guide d'intégration des photos
├── .gitignore
├── .nojekyll
└── README.md
```

---

## Modifier le contenu

Le contenu est intégré directement dans `index.html`. Pour une modification ponctuelle
(corriger un nom, un chiffre), éditez le HTML. Le fichier `assets/data.json` contient
les mêmes données sous forme structurée, à titre de référence.

---

*Rapport de restitution, juin 2026. Document de travail.*
