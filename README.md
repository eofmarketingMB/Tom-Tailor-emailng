# Déploiement sur GitHub Pages

Ce dossier contient un `index.html` prêt pour GitHub Pages avec une balise `<base>`.

## 1) Mettez vos ressources
- Copiez **votre dossier de ressources** (ex. `publication-web-resources/`) ici, au **même niveau** que `index.html`.
- Conservez les mêmes noms de dossiers/fichiers qu'en local.

## 2) Mettez à jour la balise `<base>`
Ouvrez `index.html` et remplacez :
```html
<base href="https://eofmarketingMB.github.io/Tom-Tailor-emailng/">
```
par l'URL publique de votre dépôt, par ex. :
- `https://moncompte.github.io/publication/` (racine du repo)
- `https://monorg.github.io/monrepo/`

> L'URL doit **finir par un slash** `/`.

## 3) Publiez sur GitHub Pages
1. Créez un nouveau dépôt GitHub (par ex. `publication`).
2. Uploadez tous les fichiers de ce dossier (y compris le dossier de ressources).
3. Allez dans **Settings → Pages**.
4. Sous **Build and deployment**, choisissez **Deploy from a branch**.
5. Source : `main` et dossier `/ (root)`.
6. Enregistrez : GitHub Pages génère une URL comme `https://eofmarketingMB.github.io/Tom-Tailor-emailng/`.
7. Ouvrez cette URL : vos CSS/JS/images doivent charger correctement.

## Notes
- Si vous servez le site depuis une **sous‑URL** (comme `/{REPO}/`), la balise `<base>` est indispensable pour que les chemins relatifs fonctionnent.
- Si vous renommez le dépôt, pensez à mettre à jour la `<base>`.
