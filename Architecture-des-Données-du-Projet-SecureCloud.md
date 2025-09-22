📖 Documentation Technique – SecureCloud
Modélisation et Intégration des Données (Méthode MERISE)
1. MCD (Modèle Conceptuel des Données)

Le MCD représente la vision métier et conceptuelle du projet SecureCloud.
Il est indépendant d’un SGBD (PostgreSQL, MySQL, etc.) et définit :

les entités principales,

leurs attributs,

et leurs relations.

📌 Entités principales

Utilisateur

Attributs : id, nom, email, mot_de_passe_hash, role, auth_token.

Rôle : représente les membres MSF (administrateurs, médecins, coordinateurs).

Session

Attributs : id_session, token_jwt, expiration, id_utilisateur.

Rôle : gérer les connexions actives via JWT (multi-facteur possible).

Conversation

Attributs : id_conv, type (1-to-1 ou groupe), titre.

Rôle : regroupe des messages échangés.

Message

Attributs : id_msg, contenu_chiffre, timestamp, id_utilisateur, id_conv.

Rôle : représente un message chiffré de bout en bout.

Fichier

Attributs : id_fichier, chemin, hash, taille, proprietaire, timestamp.

Rôle : fichiers médicaux ou logistiques (partagés via chiffrement et déduplication).

AuditLog

Attributs : id_log, type_event, detail, timestamp, id_utilisateur.

Rôle : traçabilité des actions (RGPD, conformité sécurité).

📌 Relations principales

Un Utilisateur peut avoir plusieurs Sessions actives (1,N).

Un Utilisateur peut envoyer plusieurs Messages (1,N).

Une Conversation regroupe plusieurs Messages (1,N).

Un Utilisateur peut posséder plusieurs Fichiers (1,N).

Un Utilisateur génère plusieurs AuditLogs (1,N).

👉 Le MCD met en avant la logique fonctionnelle de SecureCloud :
authentification, messagerie, partage de fichiers, journalisation.
Aucun détail technique (PK, FK) n’est encore appliqué.

2. MLD (Modèle Logique des Données – PostgreSQL)

Le MLD traduit le MCD en un modèle relationnel adapté à PostgreSQL.
On y ajoute :

Clés primaires (PK),

Clés étrangères (FK),

Contraintes (UNIQUE, NOT NULL, etc.).

📌 Tables et contraintes

Utilisateur

id PK, nom, email UNIQUE, mot_de_passe_hash, role.

Contraintes : email doit être unique.

Session

id_session PK, token_jwt, expiration, id_utilisateur FK.

Relation → référence Utilisateur.

Conversation

id_conv PK, type, titre.

Message

id_msg PK, contenu_chiffre, timestamp, id_utilisateur FK, id_conv FK.

Relation → dépend de Utilisateur et Conversation.

Fichier

id_fichier PK, chemin, hash UNIQUE, taille, proprietaire FK, timestamp.

Relation → propriétaire = Utilisateur.

AuditLog

id_log PK, type_event, detail, timestamp, id_utilisateur FK.

Relation → généré par Utilisateur.

📌 Contraintes importantes

UNIQUE : empêche doublons (email, hash fichier).

FK : assure l’intégrité (un message doit être lié à un utilisateur et une conversation).

timestamp : suivi temporel automatique des événements.

3. Intégration dans l’Architecture SecureCloud
🔹 API Gateway

Point d’entrée unique du client (Qt App).

Vérifie et valide les JWT auprès de l’auth_service.

Redirige vers le microservice concerné (messaging_service, files_service, etc.).

Ne manipule pas directement la base → agit comme proxy intelligent.

🔹 Microservices gRPC

Chaque microservice gère sa logique métier et interagit avec la base PostgreSQL via ce modèle.

auth_service → tables Utilisateur, Session.

messaging_service → tables Conversation, Message.

files_service → table Fichier.

audit_service → table AuditLog.

🔹 Base de données PostgreSQL

Déployée en cluster unique (évolution possible vers sharding).

Le MLD devient le MPD (Modèle Physique) avec des scripts SQL CREATE TABLE.

4. Exemple d’un scénario d’usage

👉 Un utilisateur envoie un fichier dans une conversation

Qt Client → envoie le message → API Gateway.

messaging_service reçoit la demande → appelle auth_service pour vérifier le token_jwt.

messaging_service insère un nouveau Message dans PostgreSQL.

files_service stocke le fichier chiffré (table Fichier).

audit_service consigne un AuditLog avec l’événement file_uploaded.

API Gateway renvoie confirmation → Qt Client affiche succès.

👉 Chaque étape repose sur ton MCD/MLD → chaque table a un rôle précis.