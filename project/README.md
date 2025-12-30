# Projet Docker

Le projet comprend :
- Frontend : Application React (Vite)
- Backend : API Node.js (Express)
- Database : PostgreSQL
- Docker : Dockerfiles multi-stage (dev / prod) + Docker Compose
- Secrets : mot de passe de la DB stocké dans `./secrets/db_password.txt`

---

## Installation / Lancement

##1. Cloner le projet et se placer dans le dossier :

```bash
git clone https://github.com/naelkml/Docker
cd project

##2. créer le fichier d'environnement à partir de l'exemple

cp .env.example .env

docker compose --profile dev up --build

##3.Lancement 
docker compose up -d


##Vérifier les services
docker compose ps
##Pour tester l’API :
curl http://localhost:3001/api/instruction

##4.Verifier la persistance des données 

docker exec -it projet-db-1 psql -U postgres -d evaluation
INSERT INTO instructions (message) VALUES ('Test Docker');
\q
docker compose restart
docker exec -it projet-db-1 psql -U postgres -d evaluation
SELECT * FROM instructions;


##5. Healthchecks 

docker ps

##6 Arrêter les services et supprimer les volumes
docker compose down -v