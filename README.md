# Khidma — application React

Application front-end pédagogique alignée sur le dossier UI/UX Khidma.

## Prérequis
- Node.js 18 ou plus récent
- npm

## Installation et lancement
```bash
npm install
npm run dev
```
Ouvrir l'adresse affichée par Vite (généralement http://localhost:5173).

## Production
```bash
npm run build
npm run preview
```

## Routes
- `/` : Accueil
- `/services` : Catalogue avec recherche, filtres et tri
- `/services/:serviceId` : Détail et choix du professionnel
- `/reservation/:serviceId` : Formulaire, date, créneau, validation et estimation
- `/confirmation` : Récapitulatif et impression
- `/charte` : Référence de la charte graphique

## Périmètre
Les données sont locales et simulées. Aucun back-end, paiement, envoi réel de réservation ou compte utilisateur n'est connecté. La réservation est conservée dans l'état React pendant le parcours.
