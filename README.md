# OxydeOs, le site

La page publique d'OxydeOs, un système de téléphone écrit en Rust, du noyau aux
applications, sur le Pixel 4a : ce que c'est, ce qui marche, les mesures face à
Android, le plan vers la 1.0 et les indicateurs du projet.

- `index.html` : la page d'accueil.
- `tableau-de-bord.html` : le détail complet (pilotes, sécurité, ADR, recette, écrans, Android).
- `data/*.json` : les données des deux pages.
- `ecrans/` : les captures, chacune regardée avant publication (liste dans `data/ecrans.json`).

Le site n'a ni dépendance ni étape de construction : GitHub Pages sert ce dossier
tel quel, et les pages lisent `data/` au chargement. Pour le voir en local :
`python3 -m http.server` puis http://localhost:8000.

## Mise à jour

Le site est produit depuis le dépôt du projet, privé jusqu'à la 1.0. Un outil y
régénère les données (git et GitHub en lecture seule), vérifie que rien de privé
ne sort (texte et métadonnées des images), copie le site ici et fait un commit.
Personne ne modifie ce dépôt à la main.

Le code source d'OxydeOs sera publié avec la 1.0.

## Licence

MIT, comme le projet : voir `LICENSE`.
