# Carnet d'intégration – Prototype pédagogique (React + Vite)

Projet universitaire : ce n'est pas une application officielle de la BIAT.

## Lancer le projet
1. Installer Node.js (version 18 ou plus) : https://nodejs.org
2. Dans ce dossier : `npm install` puis `npm run dev`
3. Ouvrir l'adresse affichée (en général http://localhost:5173).

## Connexion
Le compte est défini dans `src/main.jsx` (constante `ACCOUNTS`). La vérification se fait dans le navigateur, sans serveur.

## Production
`npm run build` génère le dossier `dist/` (Netlify, GitHub Pages, etc.).

## Modifier les contenus
Section `CONTENUS MODIFIABLES` de `src/main.jsx` ; couleurs dans `src/style.css`.
