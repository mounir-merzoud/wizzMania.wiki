 SecureCloud - Environnement Docker

Ce dépôt contient l'environnement **Docker** complet pour le projet **SecureCloud**, incluant une base de données **PostgreSQL** et une interface d'administration **pgAdmin 4**.

---

## Architecture

├── docker-compose.yml # Configuration Docker
├── init/
│ └── schema.sql # Script SQL de création des tables
├── data/ # Données PostgreSQL (volume, ignoré par Git)
├── pgadmin-data/ # Données pgAdmin (volume, ignoré par Git)
├── .gitignore



## ⚙️ Prérequis

Avant de démarrer, assurez-vous d’avoir installé :

- [Docker Desktop](https://www.docker.com/products/docker-desktop/)
- [Git](https://git-scm.com/downloads)

---

## 🧩 Services Docker

| Service      | Image utilisée       | Port local | Description |
|---------------|----------------------|-------------|--------------|
| `postgres`    | postgres:16          | `5432`      | Base de données principale |
| `pgadmin`     | dpage/pgadmin4:8     | `5050`      | Interface graphique d'administration PostgreSQL |

---

## 🚀 Lancement de l’environnement

1️⃣ Clonez le projet


2️⃣ Démarrez les conteneurs :

docker compose up -d


3️⃣ Vérifiez que tout est bien lancé :

docker ps


Vous devriez voir :

securecloud-db        postgres:16
securecloud-pgadmin   dpage/pgadmin4:8

🧠 Connexion à pgAdmin

1️⃣ Ouvrez votre navigateur sur :
👉 http://localhost:5050/

2️⃣ Identifiants par défaut :

Champ	Valeur
Email	merzoudmounir92@gmail.com
Mot de passe	securepass

3️⃣ Ajoutez un nouveau serveur :

Onglet General

Name : SecureCloud

Onglet Connection

Champ	Valeur
Host name/address	postgres
Port	5432
Database	securecloud
Username	secureuser
Password	securepass

💾 Cliquez sur Save, puis développez :

Servers → SecureCloud → Databases → securecloud → Schemas → public → Tables

🗃️ Script SQL (schema.sql)

Le fichier [init/schema.sql](https://github.com/mounir-merzoud/wizzMania/wiki/init/schema.sql)
 contient la création de toutes les tables nécessaires au bon fonctionnement du projet :

Utilisateurs (users)

Rôles et permissions (roles, permissions)

Fichiers (files)

Conversations et messages (conversations, messages)

Journaux de sécurité (logs_audit)

Sessions et alertes (session, alerts)

🧹 Commandes utiles

Arrêter et supprimer les conteneurs + volumes :

docker compose down -v


Relancer proprement :

docker compose up -d --build


Voir les logs d’un conteneur :

docker logs securecloud-db

👥 Collaboration

Si vous souhaitez que d’autres personnes puissent manipuler Docker :

Ajoutez-les comme collaborateurs GitHub

Ils peuvent ensuite cloner le projet et lancer :

docker compose up -d

