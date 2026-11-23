# Carnet d'intégration – Prototype pédagogique (React + Vite)

Prototype universitaire fictif : ce n'est pas une application officielle de la BIAT.

## Lancer le projet sur votre PC
1. Installer Node.js (version 18 ou plus) : https://nodejs.org
2. Ouvrir un terminal dans ce dossier, puis :
   ```
   npm install
   npm run dev
   ```
3. Ouvrir l'adresse affichée (en général http://localhost:5173).

## Version de production
`npm run build` génère le dossier `dist/` (à héberger sur Netlify, GitHub Pages, etc.).

## Modifier les contenus
Dans `src/main.jsx`, la section `CONTENUS MODIFIABLES` regroupe le diagnostic, l'évaluation finale, les étapes, quiz, simulations, tâches et le cas pratique. Les couleurs sont dans `src/style.css` (bloc « Thème carnet de bord »).

## Structure
- `index.html` : page d'entrée
- `src/main.jsx` : application React
- `src/style.css` : styles
