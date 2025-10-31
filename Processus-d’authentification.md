# Documentation complète – Processus d’authentification

Cette documentation décrit de bout en bout le fonctionnement de l’authentification du projet (microservice `auth_service`) : architecture, API gRPC, modèle de données, JWT, variables d’environnement, étapes d’exécution, exemples d’appels, sécurité et dépannage.


## Vue d’ensemble

- Protocole: gRPC (service `securecloud.auth.AuthService`)
- Stockage: PostgreSQL (schéma initial dans `init/schema.sql`)
- Jetons: JWT signés en HS256 (secret côté serveur), durée 24h
- Langage/stack: C++ (gRPC/Protobuf, libpqxx, jwt-cpp avec nlohmann_json, Crypto++)
- Déploiement DB: via `docker-compose.yml` (Postgres + pgAdmin)

Le service gRPC expose les opérations:
- RegisterUser: créer un utilisateur
- Login: authentifier et retourner un access token (JWT)
- ValidateToken: vérifier la validité d’un access token
- RefreshToken: défini dans le proto mais non implémenté côté service pour l’instant
- RevokeTokens: défini dans le proto mais non implémenté côté service pour l’instant


## Architecture et composants

- `auth_service/src/main.cpp`: bootstrap du serveur gRPC, chargement `.env`, connexion base, instanciation du service.
- `auth_service/src/service/AuthServiceImpl.*`: implémentation des RPC.
- `auth_service/src/db/Database.*`: accès PostgreSQL (utilisateurs).
- `auth_service/src/core/AuthManager.*`: génération et vérification JWT.
- `auth_service/src/core/PasswordHasher.*`: hachage mots de passe (actuellement SHA-256 simple, voir Sécurité).
- `auth_service/src/utils/EnvLoader.*`: chargement des variables d’environnement depuis `.env`.
- `auth_service/proto/auth.proto`: contrat gRPC (messages et services).
- `init/schema.sql`: schéma SQL (tables utilisateurs, rôles/permissions, sessions, etc.).
- `docker-compose.yml`: services Postgres et pgAdmin (ports 5433 et 5050 exposés).


## Contrat d’API gRPC

Package: `securecloud.auth`

### Messages (extraits)

- RegisterRequest { full_name, email, password }
- RegisterResponse { success, message }
- LoginRequest { username, password, mfa_code }
- LoginResponse { access_token, refresh_token, expires_in }
- ValidateTokenRequest { access_token }
- ValidateTokenResponse { valid, user_id, permissions[] }
- Refresh/RefreshResponse, Revoke/RevokeResponse (définis mais non implémentés côté service)

Voir le fichier `auth_service/proto/auth.proto` pour le détail complet.

### Services et statuts

- RegisterUser(RegisterRequest) → RegisterResponse
  - 200 OK si création
  - ALREADY_EXISTS si l’email existe
  - INTERNAL si erreur SQL

- Login(LoginRequest) → LoginResponse
  - 200 OK si authentifié; `access_token` rempli, `expires_in = 86400`, `refresh_token` vide (non impl.)
  - NOT_FOUND si utilisateur inconnu
  - UNAUTHENTICATED si mot de passe incorrect
  - INTERNAL si erreur serveur

- ValidateToken(ValidateTokenRequest) → ValidateTokenResponse
  - 200 OK; `valid=true|false` selon vérification JWT

- RefreshToken, RevokeTokens
  - Présents dans le proto; non implémentés dans `AuthServiceImpl` (cf. Roadmap)


## Modèle de données (PostgreSQL)

Extrait pertinent de `init/schema.sql`:

- `users`
  - `id_users SERIAL PRIMARY KEY`
  - `full_name VARCHAR(150) NOT NULL`
  - `email VARCHAR(150) NOT NULL UNIQUE`
  - `password_hash TEXT NOT NULL`
  - autres champs: `public_key`, `role_id`, `status`, timestamps, `token_jti`

- `tokens_revoked(token_jti PRIMARY KEY)`: liste noire de JTI pour révocation (utilisable quand la révocation sera implémentée)

- Rôles/permissions (`roles`, `permissions`, `role_permission`) et mécaniques de sessions/audit déjà prévues dans le schéma.

`Database.*` implémente:
- `userExists(email)`
- `registerUser(fullName, email, password_hash)`
- `getUserByEmail(email)` → `UserRecord { id, email, password_hash }`


## Gestion des JWT

`AuthManager` utilise `jwt-cpp` (traits nlohmann_json) en HS256 avec `JWT_SECRET`.

Claims émis dans `generateToken(userId)`:
- `iss` = "wizzMania-auth-service"
- `aud` = "wizzMania-clients"
- `sub` = `userId` (ID applicatif de l’utilisateur)
- `iat` (émission) et `exp` (expiration) = maintenant + 24h

Vérification (`verifyToken`):
- Algorithme HS256 avec le même secret
- Vérifie l’émetteur (`iss`)

Remarque: `ValidateToken` renvoie aujourd’hui uniquement `valid` sans peupler `user_id`/`permissions`.


## Variables d’environnement

Chargées via `EnvLoader` depuis plusieurs emplacements possibles:
- `.env` du dossier courant (exécutable)
- `.env` de `auth_service/`
- `.env` à la racine du repo

Clés supportées:
- `POSTGRES_CONN`: chaîne complète libpq, ex: `host=127.0.0.1 port=5433 dbname=securecloud user=secureuser password=securepass sslmode=disable`
- `DB_HOST`, `DB_NAME`, `DB_USER`, `DB_PASSWORD`: fallback si `POSTGRES_CONN` absent
- `JWT_SECRET`: secret HS256 pour signer/valider les JWT
- `SERVER_ADDRESS`: par défaut `0.0.0.0:50051`

⚠️ Assurez-vous que `POSTGRES_CONN` correspond aux identifiants/mappages de `docker-compose.yml`. Par défaut, compose définit:
- user/password: `secureuser/securepass`
- base: `securecloud`
- port: Postgres interne 5432 exposé sur 5433 (hôte)


## Déploiement et exécution

1) Démarrer la base de données (depuis la racine du repo):

```bash
# Windows (bash.exe)
docker compose up -d
```

2) Construire et lancer le service `auth_service` (exemple générique):

```bash
# Depuis le dossier du microservice
cd auth_service
cmake -S . -B build
cmake --build build --config Debug
# Exécuter l’artefact (exemple de chemin côté Windows/Debug)
./build/bin/Debug/auth_service.exe
```

Le service loggue entre autres:
- Résolution des chemins `.env`
- Connexion DB (masque le mot de passe dans les logs)
- Démarrage: `✅ Serveur lancé avec succès.`


## Exemples d’appels gRPC (Windows PowerShell)

Pré-requis: [grpcurl](https://github.com/fullstorydev/grpcurl) installé, et le service en cours d’exécution.

```powershell
# Paramètres utiles (adaptez les chemins)
$grpcurl   = "C:\\tools\\grpcurl.exe"   # chemin réel vers grpcurl
$importDir = "C:\\Users\\lo\\Desktop\\bbt\\wizzMania\\auth_service\\proto"
$protoFile = "auth.proto"
$server    = "localhost:50051"
```

- Créer un utilisateur

```powershell
$registerReq = @{ full_name = 'Admin'; email = 'admin@example.com'; password = 'secure' } | ConvertTo-Json -Compress
& $grpcurl -plaintext -import-path $importDir -proto $protoFile -d $registerReq $server 'securecloud.auth.AuthService/RegisterUser'
```

Réponses possibles:
- `{ "success": true, "message": "Utilisateur créé avec succès." }`
- ALREADY_EXISTS si l’email existe

- Se connecter

```powershell
$loginReq = @{ username = 'admin@example.com'; password = 'secure' } | ConvertTo-Json -Compress
$login = & $grpcurl -plaintext -import-path $importDir -proto $protoFile -d $loginReq $server 'securecloud.auth.AuthService/Login' | ConvertFrom-Json
$token = $login.access_token
$login
```

- Valider un access token

```powershell
$validateReq = @{ access_token = $token } | ConvertTo-Json -Compress
& $grpcurl -plaintext -import-path $importDir -proto $protoFile -d $validateReq $server 'securecloud.auth.AuthService/ValidateToken'
```

Notes d’usage:
- Toujours fournir `-import-path` pointant vers le dossier contenant `auth.proto`.
- Exécuter une commande par ligne (éviter les concaténations qui causent `Too many arguments`).


## Sécurité – recommandations

- Hachage mot de passe: l’implémentation actuelle utilise SHA-256 simple pour démonstration. À remplacer par Argon2id, scrypt ou bcrypt avec salage, facteur travail adaptable et vérification à durée constante.
- Rotation du secret JWT: gérer la rotation de `JWT_SECRET` et le multi-secrets (kid en header) si nécessaire.
- JTI/Blacklist: intégrer `jti` dans les JWT et utiliser `tokens_revoked` pour la révocation côté `RevokeTokens` et la validation.
- MFA: le champ `mfa_code` est prévu dans le proto; implémenter un second facteur (TOTP/SMS/email) si requis.
- Durées/permissions: Compléter `ValidateToken` pour extraire `sub` (user_id) et potentiellement joindre les permissions (via rôles/permissions en DB).
- Secrets: ne jamais consigner ni exposer en clair; éviter le commit de `.env` en production; préférer un gestionnaire de secrets.


## Dépannage

- Erreur grpcurl "must specify at least one import path":
  - Ajouter `-import-path` vers `auth_service/proto` et `-proto auth.proto`.

- Erreur grpcurl "Too many arguments":
  - Éviter d’enchaîner plusieurs commandes sur une seule ligne PowerShell.

- Échec connexion DB "password authentication failed" ou "could not translate host name":
  - Vérifier `POSTGRES_CONN` dans `.env`: user/password/port doivent correspondre à `docker-compose.yml`. Par défaut compose → `secureuser/securepass` et port 5433.
  - La base doit être démarrée (`docker compose ps`) et accessible sur `127.0.0.1:5433`.

- Le service ne charge pas `.env`:
  - Vérifier la présence de `.env` soit dans le répertoire de l’exécutable, soit dans `auth_service/.env`, soit à la racine du repo. Les logs indiquent les chemins tentés.


## Roadmap / Évolutions proposées

- Implémenter `RefreshToken` (token long vécu + rotation, stockage en DB ou cache, invalidation fine).
- Implémenter `RevokeTokens` (ajout des JTI en blacklist, vérification côté `ValidateToken`).
- Compléter `ValidateToken` pour retourner `user_id` (depuis `sub`) et éventuellement `permissions` (jointure sur rôles/permissions).
- Renforcer le hachage mot de passe (Argon2id) et ajouter un salage unique par utilisateur.
- Journaliser les tentatives d’auth (Logs/Audit déjà prévu dans le schéma) et ajouter de la détection d’anomalies.


## Références rapides

- Service: `securecloud.auth.AuthService`
- Port par défaut: `SERVER_ADDRESS` (fallback `0.0.0.0:50051`)
- DB: Postgres 16 exposé sur `localhost:5433`
- Fichiers clés:
  - Proto: `auth_service/proto/auth.proto`
  - Service: `auth_service/src/service/AuthServiceImpl.*`
  - JWT: `auth_service/src/core/AuthManager.*`
  - DB: `auth_service/src/db/Database.*`
  - Entrée: `auth_service/src/main.cpp`
  - Schéma: `init/schema.sql`
  - Compose: `docker-compose.yml`
