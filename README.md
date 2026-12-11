# FrançaisFacile Maroc

Plateforme éducative de français conforme au curriculum marocain, de la 1ère année primaire (1AEP) à la 3ème année collège (3AC) : leçons détaillées avec mini-exercices, examens normalisés (6AEP, 3AC) et contrôles continus avec corrigés, et un quiz noté sur 20.

## Technologies
- Une seule page HTML statique (`index.html`), sans étape de build
- Tailwind CSS (CDN), Google Fonts, Font Awesome
- JavaScript vanilla ; la progression est stockée dans le `localStorage` du navigateur
- Hébergé sur Netlify (`netlify.toml` publie la racine du dépôt)

## Lancer en local
Ouvrir `index.html` dans un navigateur, ou servir le dossier :

```bash
npx serve .
```
