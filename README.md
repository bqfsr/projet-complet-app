# Altavia — Projet Personnel (DWWM Bloc 1)

Conception UI/UX accessible (RGAA) sous Figma et environnement de développement conteneurisé (Git / Docker Compose) pour le projet **Altavia**.

## Liens du projet (lecture publique)

- **Dépôt GitHub :** [https://github.com/bqfsr/projet-complet-app](https://github.com/bqfsr/projet-complet-app)
- **Tableau Trello (Suivi Agile) :** [Ouvrir le tableau Trello](https://trello.com/invite/b/6b2a349cf965cb823c1d7009/ATTIa2b93d52a50d873db45c9da8c0b95b5fF0DB9FCE/projet-altavia)
- **Maquettes & Prototype Figma :** [Ouvrir le projet Figma](https://www.figma.com/design/5NOSIfjYaENwEo2Qt5A9su/Projet-ALTAVIA?node-id=1-2&t=n27EtMZKjOeDJkDQ-1)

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
   git clone https://github.com/bqfsr/projet-complet-app.git
   cd projet-complet-app
   ```

2. **Créer le fichier d'environnement à partir du modèle :**

   ```bash
   cp .env.example .env
   ```

   Sous Windows PowerShell : `Copy-Item .env.example .env`

3. **Lancer les services avec Docker Compose :**

   ```bash
   docker compose up -d
   ```

4. **Ouvrir le site :** [http://localhost:8080](http://localhost:8080)

5. **Arrêter les services :**

   ```bash
   docker compose down
   ```
