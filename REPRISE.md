# Reprise : EasyJev

Fiche pour revenir sur le projet après une pause. Dernière mise à jour : 19/12/2026.

## En ligne
- https://easyjev.orbite.dev (et https://easyjev.vercel.app)
- Hébergement : Vercel, projet `easyjev`.
- Le projet Vercel est relié à ce dépôt : **chaque push sur `main` remet le site en ligne automatiquement**. Si la construction échoue, la version précédente reste en ligne.

## Stack
Next.js + React + TypeScript, tests Vitest.

## Lancer en local
```bash
git clone https://github.com/Akfavo/EasyJev.git
cd EasyJev
cp .env.example .env.local
npm install
npm run dev
```
Vérifier avant de pousser sur `main` : `npm run lint && npm run typecheck && npm test && npm run build`.

## Secrets
Aucun. Une seule variable, publique : `NEXT_PUBLIC_SITE_URL` (l'adresse du site), voir `.env.example`.

## Dépanner vite
- Erreurs en production : logs du projet `easyjev` dans Vercel.
- Petite correction : une session Claude Code dans le cloud sur ce dépôt suffit, pas besoin de recloner.
