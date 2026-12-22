# Altavia — Projet Personnel (DWWM Bloc 1)

Conception UI/UX accessible (RGAA) sous Figma et environnement de développement conteneurisé (Git / Docker Compose) pour le projet **Altavia**.

## Liens du projet (lecture publique)

- **Dépôt GitHub :** https://github.com/bqfsr/projet-complet-app
- **Tableau Trello (Suivi Agile) :** _[https://trello.com/invite/b/6b2a349cf965cb823c1d7009/ATTIa2b93d52a50d873db45c9da8c0b95b5fF0DB9FCE/projet-altavia]_
- **Maquettes & Prototype Figma :** _[https://www.figma.com/design/5NOSIfjYaENwEo2Qt5A9su/Projet-ALTAVIA_UI-UX_Marga-Roman?node-id=1-6&t=n27EtMZKjOeDJkDQ-1]_

## Architecture technique

- **Serveur web (`web`) :** `nginx:alpine` exposé sur `http://localhost:8080` avec bind mount `./public`
- **Base de données (`db` — bonus) :** `postgres:16-alpine` isolée sur le réseau `altavia-net` avec volume persistant `pg_altavia_data`
- **Sécurité :** modèle `.env.example` versionné et fichier `.env` exclu via `.gitignore`

## Installation et lancement en local

### Prérequis
- Git
- Docker Desktop (ou Docker Engine + Docker Compose)

### Procédure

1. **Cloner le dépôt et se placer sur le projet :**
   ```bash
   git clone [https://github.com/bqfsr/projet-complet-app.git](https://github.com/bqfsr/projet-complet-app.git)
   cd projet-complet-app
