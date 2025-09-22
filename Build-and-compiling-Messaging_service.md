# Messaging Service (gRPC)

Service de messagerie temps réel (prototype) utilisant gRPC (bidirectional streaming) + messages chiffrés (placeholder).

## 1. Prérequis

macOS ARM (M1/M2). Installations Homebrew :
```bash
brew install cmake ninja grpc protobuf openssl@3
```

Vérifier :
```bash
grpc_cpp_plugin --version
protoc --version
```

## 2. Structure

```
services/messaging_service/
  proto/messaging.proto      # Définition des messages + service
  src/messaging_service.cpp  # Serveur gRPC
  src/test_client.cpp        # Client console de test
  CMakeLists.txt             # Build CMake
  build/                     # (généré) artefacts
```

## 3. Fichier proto (résumé)

Service :  
- SendMessage(EncryptedMessage) → SendAck  
- GetHistory(HistoryRequest) → HistoryResponse  
- ChatStream(stream EncryptedMessage) ↔ stream EncryptedMessage (temps réel)

Message principal : EncryptedMessage (id, conversation_id, sender_id, ciphertext, nonce, timestamp).

## 4. Compilation

Depuis la racine du dépôt ou le dossier du service :
```bash
cd services/messaging_service
rm -rf build
cmake -S . -B build -G Ninja
cmake --build build
```

Exécutables produits :
```
build/messaging_service
build/test_client
```

(Option: ajouter -DCMAKE_BUILD_TYPE=Release pour optimisation.)

## 5. Lancer le serveur

```bash
./build/messaging_service              # écoute 0.0.0.0:7002
./build/messaging_service 0.0.0.0:7500 # port custom
```

Log attendu :
```
[messaging-service] listening on 0.0.0.0:7002
```

## 6. Tester avec le client interactif

Dans un autre terminal :
```bash
./build/test_client
```

Fonctionnement :
- Envoie d'abord un message (SendMessage)
- Récupère l’historique (GetHistory)
- Entre ensuite en mode ChatStream (saisie libre)
- Tape `quit` pour fermer

Exemple :
```
[SendMessage] OK id=m_1234567890
[GetHistory] count=1
[ChatStream] type 'quit' to exit
hello
[STREAM] m_... from=tester text_size=5
quit
[ChatStream] end: OK
```

## 7. Appels manuels (optionnel) via grpcurl

```bash
brew install grpcurl
grpcurl -plaintext -d '{"conversation_id":"conv_demo","sender_id":"u1","ciphertext":"SGVsbG8="}' \
  localhost:7002 securecloud.messaging.MessagingService/SendMessage

grpcurl -plaintext -d '{"conversation_id":"conv_demo","limit":5}' \
  localhost:7002 securecloud.messaging.MessagingService/GetHistory
```

(Streaming bidirectionnel n’est pas pratique avec grpcurl pour ce proto.)

## 8. Architecture interne (serveur)

- Stockage en mémoire : std::vector (pas persistant)
- Diffusion : liste des flux actifs (ServerReaderWriter)
- Synchronisation : std::mutex
- ID message : timestamp haute résolution
- Pas encore : Auth, pagination avancée, persistance, chiffrement réel

## 9. Limitations actuelles

- Pas de JWT / permissions
- Pas de base de données
- Pas de chiffrement E2E (ciphertext = texte simulé)
- Pas de nettoyage avancé des flux inactifs
- Pas de tests unitaires

## 10. Améliorations futures

| Objectif | Idée |
|----------|------|
| Auth | JWT en metadata gRPC (header authorization) |
| Persistance | PostgreSQL (table messages) |
| Sécurité | Chiffrement côté client uniquement |
| Scalabilité | Passage à un serveur async gRPC ou NATS/Kafka pour diffusion |
| Observabilité | Metrics + logs structurés |

## 11. Dépannage rapide

| Problème | Solution |
|----------|----------|
| Fichier *_grpc.pb.* manquant | Supprimer build/ et re-cmake |
| protoc introuvable | Vérifier brew install protobuf |
| grpc_cpp_plugin introuvable | brew reinstall grpc |
| Erreur d’include messaging.grpc.pb.h | Vérifier target_include_directories + rebuild |
| Avertissements macOS version | Optionnel: set(CMAKE_OSX_DEPLOYMENT_TARGET "14.0") |

## 12. Nettoyage

```bash
rm -rf build
```

## 13. Intégration multi-services

Ajouter ce service à un orchestrateur :
- Lancer ce binaire séparément
- Communiquer via gRPC depuis un gateway / API REST traducteur

---

Contact: ajouter JWT ou base