# Projet Docker - Consignes

Le projet comprend :
- Frontend : Application React (Vite)
- Backend : API Node.js (Express)
- Database : PostgreSQL
- Docker : Dockerfiles multi-stage (dev / prod) + Docker Compose
- Secrets : mot de passe de la DB stocké dans `./secrets/db_password.txt`

---

## Installation / Lancement

1. Cloner le projet et se placer dans le dossier :

```bash
git clone <repo_url>
cd project

2. créer le fichier d'environnement à partir de l'exemple

cp .env.example .env

docker compose --profile dev up --build

3.Lancement 
docker compose up -d

