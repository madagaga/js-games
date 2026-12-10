# Basiludik

Petits jeux éducatifs (lettres et calcul) autonomes, en un seul fichier HTML chacun (aucune dépendance, aucun build).

| Jeu | Fichier |
|-----|---------|
| Mots fléchés | [`mots_fleches.html`](mots_fleches.html) |
| Mots mêlés | [`mots_meles.html`](mots_meles.html) |
| Ordre alphabétique | [`ordre_alphabetique.html`](ordre_alphabetique.html) |
| Nature des mots | [`nature_des_mots.html`](nature_des_mots.html) |
| Fractions | [`fractions.html`](fractions.html) |
| Calcul mental (prototype, CE1) | [`calcul_mental.html`](calcul_mental.html) |

`index.html` est la page d'accueil qui liste les jeux.

## Jouer en local

Ouvrir `index.html` (ou directement un des jeux) dans un navigateur.

## Hébergement sur GitHub Pages

1. Pousser le dépôt sur GitHub.
2. Dans **Settings → Pages**, choisir *Deploy from a branch*, branche `main`, dossier `/ (root)`.
3. Le site est disponible à l'adresse `https://<utilisateur>.github.io/<depot>/`.

## Ajouter un jeu

1. Déposer le fichier HTML autonome à la racine, nommé en minuscules, avec `_` et sans accent (ex. `mon_jeu.html`).
2. Ajouter une carte dans `index.html`.
3. Ajouter une ligne dans le tableau ci-dessus.
