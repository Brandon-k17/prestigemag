# Prestige Mag — site vitrine

Site statique (HTML / CSS / JS, sans build) réalisé d'après le design « Site vitrine — Accueil ».

```
index.html            page unique (accueil, prestations, à propos, produits, galerie, contact)
assets/css/style.css  styles (couleurs et polices en variables dans :root)
assets/js/main.js     menu mobile, en-tête au défilement, lien actif, animations d'apparition
assets/img/           photos
assets/logo/          logos (SVG + PNG)
```

## Lancer en local

```
python -m http.server 5500
```
puis ouvrir http://localhost:5500

## Avant la mise en ligne

- **Coordonnées** : le numéro `+237 6 12 34 56 78` / `237612345678` (liens `tel:` et `wa.me`) et l'e-mail `contact@prestigemag.com` sont ceux de la maquette. Rechercher-remplacer dans `index.html` (y compris le bloc JSON-LD dans `<head>`).
- **Réseaux sociaux** : les liens Facebook, Instagram et TikTok pointent vers les pages d'accueil des plateformes.
- **Photos** : les images de `assets/img/` viennent de la maquette et sont en basse résolution. Les remplacer par de vraies photos (≈ 1200 px de large, JPEG/WebP compressé) en gardant les mêmes noms de fichiers.
- **Mentions légales / confidentialité** : liens à brancher.
- **Adresse** : seule la ville est indiquée ; ajouter l'adresse précise (et éventuellement une carte) si souhaité.

## Hébergement

Aucun build nécessaire : déposer le dossier tel quel sur Netlify, Vercel, GitHub Pages, OVH, etc.
